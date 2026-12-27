## Parking Lot System: Low Level Design (Java)

---

### 1. Requirements

**Functional:**

- Multi-floor parking lot with multiple spot types (Compact, Large, Motorcycle, EV optional)
- Vehicle types: Motorcycle, Car, Truck
- Multiple entry and exit gates
- On entry: find a suitable free spot, park the vehicle, issue a ticket
- On exit: compute fee from duration and vehicle type, take payment, free the spot
- Show availability per floor and per spot type
- Lot full → reject entry

**Out of scope (mention verbally):** reservations, monthly passes, EV charging billing, lost ticket handling, license plate recognition

**Non-Functional:**

- Two vehicles must never get the same spot (concurrency)
- Spot allocation and pricing algorithms are swappable
- Finding a spot should be fast (the hot path)

---

### 2. Core Entities

|Entity|Responsibility|
|---|---|
|`VehicleType`|Enum: MOTORCYCLE, CAR, TRUCK|
|`SpotType`|Enum: MOTORCYCLE, COMPACT, LARGE|
|`Vehicle`|License plate + type|
|`ParkingSpot`|Id, type, occupied flag, atomic reserve/release|
|`ParkingFloor`|Spots grouped by type, finds a free spot|
|`ParkingLot`|Singleton facade: floors, gates, entry/exit flow|
|`Ticket`|Vehicle, spot, entry time, exit time|
|`SpotAllocationStrategy`|Strategy: which spot to choose|
|`PricingStrategy`|Strategy: how to compute the fee|
|`PaymentMethod`|Strategy: Cash, Card, UPI|

---

### 3. Class Diagram (textual)

```
ParkingLot (Singleton)
  ├── List<ParkingFloor>
  │       └── Map<SpotType, Queue<ParkingSpot>>   ← free spots per type
  ├── SpotAllocationStrategy (interface)
  │       ├── NearestFloorStrategy
  │       └── LeastOccupiedFloorStrategy
  ├── PricingStrategy (interface)
  │       ├── HourlyPricingStrategy
  │       └── FlatRatePricingStrategy
  └── Map<String, Ticket>                         ← active tickets

Ticket
  ├── Vehicle
  ├── ParkingSpot
  ├── entryTime / exitTime
  └── id

Vehicle (abstract)
  ├── Motorcycle
  ├── Car
  └── Truck
```

---

### 4. Enums

```java
public enum VehicleType { MOTORCYCLE, CAR, TRUCK }

public enum SpotType { MOTORCYCLE, COMPACT, LARGE }
```

**Vehicle → eligible spot types** (smallest first, so small vehicles don't hog big spots unless nothing else is free):

```java
import java.util.List;

public class SpotCompatibility {
    public static List<SpotType> eligibleSpots(VehicleType type) {
        switch (type) {
            case MOTORCYCLE: return List.of(SpotType.MOTORCYCLE, SpotType.COMPACT, SpotType.LARGE);
            case CAR:        return List.of(SpotType.COMPACT, SpotType.LARGE);
            case TRUCK:      return List.of(SpotType.LARGE);
            default: throw new IllegalArgumentException("Unknown type");
        }
    }
}
```

---

### 5. Core Classes

#### `Vehicle.java`

```java
public class Vehicle {
    private final String licensePlate;
    private final VehicleType type;

    public Vehicle(String licensePlate, VehicleType type) {
        this.licensePlate = licensePlate;
        this.type = type;
    }

    public String getLicensePlate() { return licensePlate; }
    public VehicleType getType()    { return type; }
}
```

> `Vehicle` is a single class with a type enum rather than `Car`/`Truck` subclasses, because vehicles here differ only in data, not behavior. Subclasses would be justified only if each had its own logic. (Ask the interviewer, but this is the simpler choice.)

---

#### `ParkingSpot.java`

`tryOccupy()` is a check-and-set in one `synchronized` method, so two gates can't claim the same spot.

```java
public class ParkingSpot {
    private final String id;
    private final SpotType type;
    private final int floorNumber;
    private boolean occupied;

    public ParkingSpot(String id, SpotType type, int floorNumber) {
        this.id = id;
        this.type = type;
        this.floorNumber = floorNumber;
    }

    public synchronized boolean tryOccupy() {
        if (occupied) return false;
        occupied = true;
        return true;
    }

    public synchronized void free() { occupied = false; }

    public synchronized boolean isOccupied() { return occupied; }

    public String getId()        { return id; }
    public SpotType getType()    { return type; }
    public int getFloorNumber()  { return floorNumber; }
}
```

---

#### `ParkingFloor.java`

Free spots are kept in a **queue per spot type**, so finding one is O(1) instead of scanning every spot on every entry. Occupying removes from the queue; freeing adds back.

```java
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ConcurrentLinkedQueue;

public class ParkingFloor {
    private final int floorNumber;
    private final Map<SpotType, Queue<ParkingSpot>> freeSpots = new ConcurrentHashMap<>();

    public ParkingFloor(int floorNumber) {
        this.floorNumber = floorNumber;
        for (SpotType t : SpotType.values())
            freeSpots.put(t, new ConcurrentLinkedQueue<>());
    }

    public void addSpot(ParkingSpot spot) {
        freeSpots.get(spot.getType()).add(spot);
    }

    /** Takes a free spot of this type, or returns null. Poll is atomic, so no two callers get the same spot. */
    public ParkingSpot takeSpot(SpotType type) {
        ParkingSpot spot = freeSpots.get(type).poll();
        if (spot != null) spot.tryOccupy();
        return spot;
    }

    public void releaseSpot(ParkingSpot spot) {
        spot.free();
        freeSpots.get(spot.getType()).add(spot);
    }

    public int availableCount(SpotType type) { return freeSpots.get(type).size(); }
    public int totalAvailable() {
        return freeSpots.values().stream().mapToInt(Queue::size).sum();
    }
    public int getFloorNumber() { return floorNumber; }
}
```

---

#### `Ticket.java`

```java
import java.time.LocalDateTime;
import java.util.UUID;

public class Ticket {
    private final String id = UUID.randomUUID().toString().substring(0, 8);
    private final Vehicle vehicle;
    private final ParkingSpot spot;
    private final LocalDateTime entryTime;
    private LocalDateTime exitTime;

    public Ticket(Vehicle vehicle, ParkingSpot spot) {
        this.vehicle = vehicle;
        this.spot = spot;
        this.entryTime = LocalDateTime.now();
    }

    public void markExit(LocalDateTime time) { this.exitTime = time; }

    public String getId()                { return id; }
    public Vehicle getVehicle()          { return vehicle; }
    public ParkingSpot getSpot()         { return spot; }
    public LocalDateTime getEntryTime()  { return entryTime; }
    public LocalDateTime getExitTime()   { return exitTime; }
}
```

---

### 6. Spot Allocation (Strategy Pattern)

```java
import java.util.List;

public interface SpotAllocationStrategy {
    /** Returns a reserved spot for this vehicle, or null if none available. */
    ParkingSpot allocate(List<ParkingFloor> floors, Vehicle vehicle);
}
```

#### `NearestFloorStrategy.java`

Lowest floor first (closest to the entrance), and within a floor, the smallest suitable spot type.

```java
import java.util.List;

public class NearestFloorStrategy implements SpotAllocationStrategy {
    @Override
    public ParkingSpot allocate(List<ParkingFloor> floors, Vehicle vehicle) {
        List<SpotType> eligible = SpotCompatibility.eligibleSpots(vehicle.getType());

        for (ParkingFloor floor : floors) {
            for (SpotType type : eligible) {
                ParkingSpot spot = floor.takeSpot(type);
                if (spot != null) return spot;
            }
        }
        return null;
    }
}
```

A `LeastOccupiedFloorStrategy` would iterate floors sorted by `totalAvailable()` descending to spread load; same interface, different loop.

---

### 7. Pricing (Strategy Pattern)

```java
public interface PricingStrategy {
    double calculateFee(Ticket ticket);
}
```

#### `HourlyPricingStrategy.java`

```java
import java.time.Duration;
import java.util.Map;

public class HourlyPricingStrategy implements PricingStrategy {
    private final Map<VehicleType, Double> ratePerHour = Map.of(
        VehicleType.MOTORCYCLE, 10.0,
        VehicleType.CAR,        20.0,
        VehicleType.TRUCK,      40.0
    );

    @Override
    public double calculateFee(Ticket ticket) {
        long minutes = Duration.between(ticket.getEntryTime(), ticket.getExitTime()).toMinutes();
        long hours = Math.max(1, (long) Math.ceil(minutes / 60.0));   // minimum 1 hour, round up
        return hours * ratePerHour.get(ticket.getVehicle().getType());
    }
}
```

#### `FlatRatePricingStrategy.java`

```java
public class FlatRatePricingStrategy implements PricingStrategy {
    private final double flatFee;
    public FlatRatePricingStrategy(double flatFee) { this.flatFee = flatFee; }

    @Override
    public double calculateFee(Ticket ticket) { return flatFee; }
}
```

---

### 8. Payment (Strategy Pattern)

```java
public interface PaymentMethod {
    boolean pay(double amount);
}

public class CashPayment implements PaymentMethod {
    @Override public boolean pay(double amount) {
        System.out.println("Collected Rs." + amount + " in cash");
        return true;
    }
}

public class CardPayment implements PaymentMethod {
    @Override public boolean pay(double amount) {
        System.out.println("Charged Rs." + amount + " to card");
        return true;
    }
}
```

---

### 9. ParkingLot (Singleton + Facade)

```java
import java.time.LocalDateTime;
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

public class ParkingLot {
    private static volatile ParkingLot instance;

    private final List<ParkingFloor> floors = new ArrayList<>();
    private final Map<String, Ticket> activeTickets = new ConcurrentHashMap<>();
    private SpotAllocationStrategy allocationStrategy;
    private PricingStrategy pricingStrategy;

    private ParkingLot(SpotAllocationStrategy a, PricingStrategy p) {
        this.allocationStrategy = a;
        this.pricingStrategy = p;
    }

    public static ParkingLot getInstance(SpotAllocationStrategy a, PricingStrategy p) {
        if (instance == null) {
            synchronized (ParkingLot.class) {
                if (instance == null) instance = new ParkingLot(a, p);
            }
        }
        return instance;
    }

    public void addFloor(ParkingFloor floor) { floors.add(floor); }

    /** ENTRY: allocate a spot, issue a ticket. */
    public Ticket parkVehicle(Vehicle vehicle) {
        if (activeTickets.values().stream()
                .anyMatch(t -> t.getVehicle().getLicensePlate().equals(vehicle.getLicensePlate())))
            throw new IllegalStateException("Vehicle already parked: " + vehicle.getLicensePlate());

        ParkingSpot spot = allocationStrategy.allocate(floors, vehicle);
        if (spot == null)
            throw new IllegalStateException("Parking lot full for " + vehicle.getType());

        Ticket ticket = new Ticket(vehicle, spot);
        activeTickets.put(ticket.getId(), ticket);
        System.out.println("Ticket " + ticket.getId() + " | " + vehicle.getLicensePlate()
            + " -> spot " + spot.getId() + " (floor " + spot.getFloorNumber() + ")");
        return ticket;
    }

    /** EXIT: compute fee, take payment, free the spot. */
    public double unparkVehicle(String ticketId, PaymentMethod paymentMethod) {
        Ticket ticket = activeTickets.get(ticketId);
        if (ticket == null)
            throw new IllegalArgumentException("Invalid or already used ticket: " + ticketId);

        ticket.markExit(LocalDateTime.now());
        double fee = pricingStrategy.calculateFee(ticket);

        if (!paymentMethod.pay(fee))
            throw new IllegalStateException("Payment failed, vehicle cannot exit");

        activeTickets.remove(ticketId);                 // only after successful payment
        ParkingFloor floor = floors.get(ticket.getSpot().getFloorNumber());
        floor.releaseSpot(ticket.getSpot());
        return fee;
    }

    public void printAvailability() {
        for (ParkingFloor f : floors) {
            System.out.println("Floor " + f.getFloorNumber()
                + " | Motorcycle: " + f.availableCount(SpotType.MOTORCYCLE)
                + " | Compact: "    + f.availableCount(SpotType.COMPACT)
                + " | Large: "      + f.availableCount(SpotType.LARGE));
        }
    }

    public void setAllocationStrategy(SpotAllocationStrategy s) { this.allocationStrategy = s; }
    public void setPricingStrategy(PricingStrategy p)           { this.pricingStrategy = p; }
}
```

---

### 10. Main (Driver)

```java
public class Main {
    public static void main(String[] args) {
        ParkingLot lot = ParkingLot.getInstance(
            new NearestFloorStrategy(), new HourlyPricingStrategy());

        // Build 2 floors: each with 1 motorcycle, 2 compact, 1 large spot
        for (int f = 0; f < 2; f++) {
            ParkingFloor floor = new ParkingFloor(f);
            floor.addSpot(new ParkingSpot("F" + f + "-M1", SpotType.MOTORCYCLE, f));
            floor.addSpot(new ParkingSpot("F" + f + "-C1", SpotType.COMPACT, f));
            floor.addSpot(new ParkingSpot("F" + f + "-C2", SpotType.COMPACT, f));
            floor.addSpot(new ParkingSpot("F" + f + "-L1", SpotType.LARGE, f));
            lot.addFloor(floor);
        }

        lot.printAvailability();

        Ticket t1 = lot.parkVehicle(new Vehicle("TN01-1234", VehicleType.CAR));
        Ticket t2 = lot.parkVehicle(new Vehicle("TN02-5678", VehicleType.TRUCK));
        Ticket t3 = lot.parkVehicle(new Vehicle("TN03-9999", VehicleType.MOTORCYCLE));

        lot.printAvailability();

        double fee = lot.unparkVehicle(t1.getId(), new CashPayment());
        System.out.println("Fee: Rs." + fee);

        // Reusing a used ticket is rejected
        try {
            lot.unparkVehicle(t1.getId(), new CashPayment());
        } catch (IllegalArgumentException e) {
            System.out.println("Blocked: " + e.getMessage());
        }
    }
}
```

**Output:**

```
Floor 0 | Motorcycle: 1 | Compact: 2 | Large: 1
Floor 1 | Motorcycle: 1 | Compact: 2 | Large: 1
Ticket a1b2c3d4 | TN01-1234 -> spot F0-C1 (floor 0)
Ticket e5f6a7b8 | TN02-5678 -> spot F0-L1 (floor 0)
Ticket c9d0e1f2 | TN03-9999 -> spot F0-M1 (floor 0)
Floor 0 | Motorcycle: 0 | Compact: 1 | Large: 0
Floor 1 | Motorcycle: 1 | Compact: 2 | Large: 1
Collected Rs.20.0 in cash
Fee: Rs.20.0
Blocked: Invalid or already used ticket: a1b2c3d4
```

---

### 11. Design Patterns Used

|Pattern|Where|Why|
|---|---|---|
|**Singleton**|`ParkingLot`|One lot, one source of truth|
|**Strategy**|`SpotAllocationStrategy`, `PricingStrategy`, `PaymentMethod`|Swap algorithms without touching `ParkingLot`|
|**Facade**|`ParkingLot`|Gates call only `parkVehicle` / `unparkVehicle`|
|**Index on write**|Free-spot queues per type|O(1) spot lookup on the hot path|

---

### 12. Extensibility Points

|What|How|
|---|---|
|**EV spots / charging**|Add `SpotType.EV`; add EV to eligible list for electric vehicles; charge via `PricingStrategy`|
|**Handicapped spots**|New `SpotType.ACCESSIBLE` with a vehicle flag in `Vehicle`|
|**Peak / weekend pricing**|New `PricingStrategy` reading the time from the ticket|
|**Monthly pass holders**|Add a `PassService`; skip pricing if the plate has a valid pass|
|**Multiple gates**|`EntryGate` / `ExitGate` classes that call the same `ParkingLot` methods (already thread-safe)|
|**Display boards**|Observer on `ParkingFloor` that updates when counts change|
|**Lost ticket**|Look up the active ticket by license plate, then charge a penalty fee|
|**Reservations**|Add a `RESERVED` spot state with an expiry time|

---

### Interview Tip

Cover these points:

1. **Why `Vehicle` is not subclassed:** only data differs. Say you'd subclass if behavior differed.
2. **Vehicle → spot compatibility** as a separate rule (a car can use a large spot but a truck can't use a compact one). Allocate smallest-fit first.
3. **Free-spot queues per type** instead of scanning all spots. Mention that `poll()` on a concurrent queue gives atomic allocation without a global lock.
4. **Payment before freeing the spot.** The ticket is removed and the spot freed only after payment succeeds, so a failed payment doesn't leak a free spot.
5. **Strategies** for allocation, pricing and payment.

Say out loud: fees would use `BigDecimal` in production, and `floors.get(floorNumber)` assumes floors are added in order. A `Map<Integer, ParkingFloor>` is safer.



#NOTES

1. ParkingLot singleton instance - 2 strategies - selection & pricing
2. Floor - contains ParkingSpots in all SpotTypes. Will be set into ParkingLot
3. ParkingSpot - id(F1-M1, F1-C1, F1-L1), floor, SpotType. C1 - C is Compact
4. Above are structure of ParkingLot(one time)
5. Ticket - contains Vehicle, entryTime, exitTime, price