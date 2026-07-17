# LLD Interview Prep — Parking Lot (Full Walkthrough)

> A practical, interview-focused walkthrough for designing a Parking Lot system—and a reusable six-step framework for approaching other Low-Level Design problems.

## Table of Contents

- [The Six-Step LLD Framework](#the-six-step-lld-framework)
- [Step 1 — Requirements Gathering](#step-1--requirements-gathering)
- [Step 2 — Extract Classes](#step-2--extract-classes-nouns-from-the-requirements)
- [Step 3 — Relationships & UML](#step-3--relationships--uml)
- [Step 4 — Where Patterns Actually Belong](#step-4--where-patterns-actually-belong)
- [Step 5 — Critiquing the Initial Design](#step-5--critiquing-your-existing-code-this-is-genuinely-good-practice-material)
- [Step 6 — SOLID Principles](#step-6--solid-in-one-paragraph-each-the-vocabulary-interviewers-expect)
- [How to Pace a 45-Minute Round](#how-to-pace-a-45-minute-round)
- [Practice List](#practice-list-same-6-step-process-different-nouns-each-time)

## The Six-Step LLD Framework

First: every LLD round follows almost the exact same skeleton, no matter what the prompt is (parking lot, elevator, tic-tac-toe, splitwise, vending machine...). Once you internalize the skeleton, the "scary" part disappears — you're just filling in the same 6 boxes with different content each time. That's the real goal of this doc: not "the perfect parking lot," but a repeatable process you can run on anything.

**The skeleton:**
1. Clarify requirements (functional + non-functional)
2. Extract nouns → candidate classes
3. Extract verbs/relationships → UML (associations, inheritance)
4. Identify *where* a design pattern actually earns its place
5. Write skeleton code (interfaces first, then implementations)
6. Talk through extensibility ("what if we add X?")

Interviewers are grading your **process**, not whether you memorized the "correct" Parking Lot design. Talking out loud through steps 1–6 is worth more than silently producing perfect code.

---

## Step 1 — Requirements Gathering

You're handed one sentence: *"Design a parking lot system."* Don't start coding. Ask 2–4 clarifying questions out loud — this is a signal of maturity, not weakness.

**Questions to ask the interviewer:**
- What vehicle types must we support? (car, motorcycle, truck, bus?)
- Multiple spot sizes? Any special rules (motorcycle fits anywhere, truck needs large)?
- Multiple floors?
- Do we need entry/exit gates, tickets, payment?
- Pricing model — flat rate, per-hour, per-vehicle-type?
- Do we need to display real-time availability?
- Concurrency — multiple cars parking at once? (usually "assume single-threaded unless asked")

### Functional Requirements (write these down before coding)
- FR1: The system shall support parking spots of types COMPACT, REGULAR, LARGE.
- FR2: The system shall support vehicles of types MOTORCYCLE, CAR, TRUCK, BUS.
- FR3: A vehicle shall be assigned the smallest spot type it fits in.
- FR4: The system shall park a vehicle, given availability, and track which spot it occupies.
- FR5: The system shall remove a vehicle and free its spot.
- FR6: The system shall report available spot counts and detailed occupancy.
- FR7 (extension): The system shall issue a ticket on entry and compute a fee on exit.

### Non-Functional Requirements (say these even if you don't implement all of them — it shows you know they exist)
- NFR1: Extensible — adding a new vehicle type or spot type shouldn't require rewriting existing classes (Open/Closed).
- NFR2: Thread-safe if multiple entry points park cars concurrently.
- NFR3: O(1) or near-O(1) spot lookup at scale (not a linear scan over thousands of spots).
- NFR4: Memory-safe — no leaks, no dangling pointers (very relevant to your current raw-pointer code).

Interviewers love hearing NFRs even if you only *address* one or two in code — it shows breadth of thinking.

---

## Step 2 — Extract Classes (nouns from the requirements)

Underline the nouns in your FRs: *vehicle, parking spot, parking lot, floor, ticket, payment, gate.* Each noun is a **candidate class**. Then ask "does this noun have its own data + behavior, or is it just a property?" — that's what separates a class from an enum/field.

| Candidate | Class or just a field? |
|---|---|
| Vehicle | Class — has state (plate, color) + behavior |
| ParkingSpot | Class — has state (occupied?) + behavior (canFit) |
| ParkingLot | Class — orchestrates spots |
| VehicleType, SpotType | Enum — no behavior of their own |
| Ticket | Class (extension) — timestamp, spot, vehicle |
| ParkingFee / PricingStrategy | Class (extension) — pure behavior, no state → good Strategy candidate |
| ParkingFloor | Class (extension, if multi-floor) |

This mirrors what you already have: `Vehicle`, `ParkingSpot`, `ParkingLot`, plus two enums. That's a genuinely solid first pass — most candidates start here.

---

## Step 3 — Relationships & UML

Before drawing anything, know the 4 relationship types UML cares about, because interviewers will ask "is that composition or aggregation?" and want you to justify it:

| Relationship | Meaning | Example in this system |
|---|---|---|
| **Association** | "uses/knows about," no ownership | `ParkingLot` knows about `Vehicle` briefly during `parkVehicle()` |
| **Aggregation** | "has-a," but child can outlive parent | A `Vehicle` isn't owned by the `ParkingSpot` — it drives away independently |
| **Composition** | "owns-a," child dies with parent | `ParkingLot` **owns** its `ParkingSpot`s — when the lot is destroyed, spots are destroyed (this is exactly what your destructor does with `delete spot`) |
| **Inheritance / Realization** | "is-a" / "implements-a" | e.g. if you add `interface PricingStrategy` and `HourlyPricing implements PricingStrategy` |

### Class diagram (text form — draw this on a whiteboard in the interview)

```mermaid
classDiagram
    class ParkingLot {
        -spots: vector
        -occupied: map
        +parkVehicle()
        +removeVehicle()
    }
    class ParkingSpot {
        -type: SpotType
        -available: bool
        +canFitVehicle()
        +parkVehicle()
    }
    class Vehicle {
        -licensePlate
        -type: VehicleType
        +getType()
    }

    ParkingLot "1" *-- "1..*" ParkingSpot : owns
    ParkingSpot "0..1" o-- "1" Vehicle : accommodates
```

<details>
<summary>Text-only diagram (useful for whiteboard practice)</summary>


```
                 ┌────────────────┐
                 │   ParkingLot   │
                 ├────────────────┤
                 │ -spots: vector │◆── composition (owns spots)
                 │ -occupied: map │
                 ├────────────────┤
                 │ +parkVehicle() │
                 │ +removeVehicle │
                 └───────┬────────┘
                         │ 1..*
                         ▼
                 ┌────────────────┐        ┌───────────────┐
                 │  ParkingSpot   │◇──────▶│    Vehicle    │  (association,
                 ├────────────────┤  0..1  ├───────────────┤   not owned)
                 │ -type: SpotType│        │ -licensePlate │
                 │ -available:bool│        │ -type         │
                 ├────────────────┤        ├───────────────┤
                 │ +canFitVehicle │        │ +getType()    │
                 │ +parkVehicle() │        └───────────────┘
                 └────────────────┘
```

</details>

The arrow direction and diamond (◆ filled = composition, ◇ open = aggregation) are the details interviewers check for. If you say "ParkingLot *has* spots" without knowing which kind of "has," that's a small but noticeable gap.

---

## Step 4 — Where Patterns Actually Belong

This is the part that overwhelms people because courses dump 10+ patterns on you at once. In a 45-minute interview you'll realistically justify **2–3 patterns, well**, not name-drop all of them. Here's each pattern explained from scratch, with the litmus test for "should I use this here," using your Parking Lot as the running example.

### Singleton
**What it is:** guarantees a class has exactly one instance, globally accessible.
**Mental model:** there's only one "President" object in a country-modeling app — it doesn't make sense to have two.
**Minimal code:**
```cpp
class ParkingLot {
private:
    static ParkingLot* instance;
    ParkingLot() {}  // private constructor
public:
    static ParkingLot* getInstance() {
        if (!instance) instance = new ParkingLot();
        return instance;
    }
};
```
**Does it belong here?** Debatable — a real building might have exactly one parking lot object in memory, so it's a *defensible* choice, but many interviewers consider Singleton overused/an anti-pattern (global mutable state, hard to test, hard to have multiple lots later). **Best answer:** "I could make ParkingLot a Singleton since there's conceptually one lot, but I'd rather just instantiate it once in `main` and pass it by reference — same effect, easier to test, and doesn't preclude multiple lots later." Saying this shows judgment, not just pattern-matching.

### Factory Method
**What it is:** centralizes object creation logic so callers don't need `if/else`/`switch` chains to decide which concrete class to build.
**Mental model:** you order "a coffee" from a barista; you don't personally decide grind size, milk ratio, etc. — the barista (factory) encapsulates that decision logic.
**Where it fits:** your constructor already has this smell:
```cpp
for (int i = 0; i < numCompact; i++) spots.push_back(new ParkingSpot(spotNumber++, SpotType::COMPACT));
for (int i = 0; i < numRegular; i++) spots.push_back(new ParkingSpot(spotNumber++, SpotType::REGULAR));
for (int i = 0; i < numLarge; i++)  spots.push_back(new ParkingSpot(spotNumber++, SpotType::LARGE));
```
Pull this into a factory:
```cpp
class ParkingSpotFactory {
public:
    static ParkingSpot* createSpot(int number, SpotType type) {
        return new ParkingSpot(number, type);
    }
};
```
It looks trivial now, but pays off the moment spot creation gets complicated (e.g. `LARGE` spots need EV chargers attached, `COMPACT` needs a sensor object). The constructor stays clean; only the factory changes.

### Strategy
**What it is:** swap an *algorithm* at runtime without touching the class that uses it.
**Mental model:** a GPS app choosing "fastest route" vs "shortest route" vs "avoid tolls" — same interface, different logic plugged in.
**Where it fits (the highest-value pattern for this problem):** fee calculation. Different vehicle types / durations need different pricing, and pricing changes independently of `ParkingLot` itself:
```cpp
class PricingStrategy {
public:
    virtual double calculateFee(VehicleType type, int minutesParked) const = 0;
    virtual ~PricingStrategy() = default;
};

class HourlyPricing : public PricingStrategy {
public:
    double calculateFee(VehicleType type, int minutesParked) const override {
        double rate = (type == VehicleType::TRUCK || type == VehicleType::BUS) ? 5.0 : 2.0;
        return rate * (minutesParked / 60.0);
    }
};
```
`ParkingLot` holds a `PricingStrategy*` and calls `strategy->calculateFee(...)` — it never needs to know *how* fees are computed, so adding "FlatRatePricing" or "WeekendDiscountPricing" later touches zero existing code. This is a textbook example of the **Open/Closed Principle**.

### Observer
**What it is:** objects (*observers*) subscribe to another object (*subject*) and get notified automatically when its state changes.
**Mental model:** YouTube subscribers get notified when a channel uploads — the channel doesn't know or care who's subscribed.
**Where it fits:** a display board showing "X spots available" that updates the moment a car parks/leaves, without `ParkingLot` needing to know about the display's internals:
```cpp
class Observer { public: virtual void update(int availableSpots) = 0; };

class DisplayBoard : public Observer {
public:
    void update(int availableSpots) override {
        std::cout << "Spots available: " << availableSpots << std::endl;
    }
};
```
`ParkingLot` keeps a `vector<Observer*>` and calls `observer->update(availableSpots)` inside `parkVehicle`/`removeVehicle`. Good to *mention* even if you don't fully implement it — shows you think about how the system reacts to change, not just data storage.

### State
**What it is:** an object's behavior changes based on its internal state, modeled as separate state classes instead of a bunch of `if (status == X)` checks scattered everywhere.
**Mental model:** a traffic light — its "go/stop" behavior is entirely determined by which state (Red/Yellow/Green) it's currently in.
**Where it fits:** your `ParkingSpot` is already implicitly a 2-state machine (`available` / `occupied`). It's simple enough that a plain boolean is fine — but if you added a third state like `RESERVED` or `OUT_OF_SERVICE`, a boolean starts to strain and State becomes the right call. Good line to say in interview: *"Right now a bool is enough for two states, but if we add OUT_OF_SERVICE or RESERVED, I'd refactor this into a State pattern so ParkingSpot delegates behavior to a SpotState object instead of growing more booleans."*

### Quick-reference table (say this out loud if asked "what patterns do you know")

| Pattern | One-line purpose | Signal that you need it |
|---|---|---|
| Singleton | exactly one instance | "there should only ever be one of X" |
| Factory | centralize object creation | `switch`/`if-else` picking which class to `new` |
| Strategy | swap an algorithm at runtime | "the *how* varies but the *what* doesn't" |
| Observer | notify dependents on state change | "when X happens, several unrelated things should react" |
| Decorator | add responsibilities without subclass explosion | "I want optional add-ons stacked on a base object" (e.g. EV-charging spot = ParkingSpot + charging add-on) |
| State | behavior depends on internal state | "a bunch of `if (status==...)` checks are spreading across methods" |

You don't need more than this list for 90% of LLD rounds. Don't try to force all six into one design — pick the 2–3 that solve a real problem you can point to.

---

## Step 5 — Critiquing Your Existing Code (this is genuinely good practice material)

Your code is a reasonable first pass. Here's what an interviewer would flag, roughly in order of importance:

1. **Raw pointers + manual `delete` everywhere.** `ParkingLot` owns its spots via `new`/`delete` — that's composition done correctly, but with `std::unique_ptr<ParkingSpot>` instead of raw pointers, you get the same ownership semantics *and* the compiler prevents leaks/double-frees for free. This is close to a "must fix" in most interviews today.
2. **`canFitVehicle` uses a `switch` on `VehicleType`.** Every time you add a vehicle type, you must edit this method — that's an Open/Closed violation. A cleaner version pushes "can I fit in X spot?" logic onto the `Vehicle` (or a small rules object), so `ParkingSpot` doesn't need to know every vehicle type that will ever exist.
3. **No pricing/ticket concept yet.** Interviewers almost always push toward "now add fees" as a follow-up — pre-empting it with `PricingStrategy` (Step 4 above) earns you points before they even ask.
4. **`ParkingLot` does a bit too much** (spot creation + parking logic + display). Not a real problem at this size, but worth naming: *"If this grew, I'd split display/reporting into a separate `ParkingLotReporter` — Single Responsibility."*
5. **`findAvailableSpot` is O(n) linear scan.** Fine for a toy problem; worth mentioning that at scale you'd bucket spots by type in a `map<SpotType, vector<ParkingSpot*>>` for O(1) average lookup — ties back to NFR3 above.

Being able to critique your *own* working code like this, unprompted, is one of the strongest signals you can give in an LLD round.

---

## Step 6 — SOLID, in one paragraph each (the vocabulary interviewers expect)

- **S — Single Responsibility:** a class should have one reason to change. (`ParkingLot` mixing spot-creation + reporting is a mild SRP smell.)
- **O — Open/Closed:** open for extension, closed for modification. (Strategy pattern for pricing is the textbook fix.)
- **L — Liskov Substitution:** a subclass should be usable anywhere its base class is expected without breaking behavior. (If `Bus` overrides `canFit` in a way that breaks assumptions `Car` relies on elsewhere, that's an LSP violation.)
- **I — Interface Segregation:** don't force a class to implement methods it doesn't need. (Don't make one giant `Vehicle` interface with `honk()`, `loadCargo()`, `carryPassengers()` all together — split by capability.)
- **D — Dependency Inversion:** depend on abstractions, not concrete classes. (`ParkingLot` should depend on `PricingStrategy*` — an interface — not on a concrete `HourlyPricing` class directly.)

---

## How to Pace a 45-Minute Round

| Time | Activity |
|---|---|
| 0–5 min | Clarify requirements out loud, write FR/NFR bullets |
| 5–10 min | List candidate classes, sanity-check with interviewer |
| 10–20 min | Draw class diagram (whiteboard/doc), narrate relationships |
| 20–35 min | Write code — interfaces/abstract classes first, then concrete classes, narrate pattern choices as you go |
| 35–45 min | Interviewer adds a twist ("now add EV charging" / "now add multiple floors" / "now make it thread-safe") — this is where Strategy/Factory/Observer choices pay off, since you extend instead of rewrite |

That last row is the actual test. Interviewers plant the twist specifically to see if your design *absorbs* the change or requires surgery. This is why "where do patterns fit" (Step 4) matters more than memorizing pattern syntax.

---

## Practice List (same 6-step process, different nouns each time)

Run this exact skeleton on each of these — they're the most common LLD prompts:
- Elevator system
- Tic-Tac-Toe / Chess
- Splitwise (expense sharing)
- Vending machine
- BookMyShow / movie ticket booking
- Rate limiter
- Library management system

Same process every time: requirements → nouns → UML → *which 2–3 patterns actually solve a real problem here* → code → extension twist.

---

**One thing worth saying to yourself before the round:** you already independently arrived at a composition relationship (`ParkingLot` owning `ParkingSpot`s via its destructor), a clean enum-based type system, and a reasonable single-responsibility split across four files. That's not "not knowing LLD" — that's most of the foundation already in place. The patterns layer on top of what you have; they don't replace it.
