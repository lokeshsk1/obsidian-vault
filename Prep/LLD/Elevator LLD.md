## Elevator System: Low Level Design (Java)

---

### 1. Requirements

**Functional:**

- A building with N floors and M elevators
- Two kinds of requests:
    - **External:** a person on a floor presses UP or DOWN
    - **Internal:** a person inside the elevator presses a destination floor
- A dispatcher assigns each external request to the best elevator
- Each elevator serves requests efficiently (keeps moving in one direction, serving stops on the way, then reverses)
- Doors open/close at each stop; elevators have a capacity limit
- Emergency stop and maintenance mode (out of service)

**Out of scope (mention verbally):** express/zoned elevators, destination dispatch (keypad outside), VIP/fire mode, door sensors

**Non-Functional:**

- Dispatch algorithm swappable (Strategy)
- Thread-safe: requests arrive concurrently while elevators move
- Each elevator runs independently

---

### 2. Core Entities

|Entity|Responsibility|
|---|---|
|`Direction`|Enum: UP, DOWN, IDLE|
|`ElevatorState`|Enum: MOVING, STOPPED, OUT_OF_SERVICE|
|`Request`|Floor + direction (external) or just floor (internal)|
|`Elevator`|Current floor, direction, pending stops; moves and serves them|
|`ElevatorController`|Runs one elevator's movement loop (SCAN algorithm)|
|`Dispatcher`|Picks the best elevator for an external request|
|`DispatchStrategy`|Interface for the selection algorithm|
|`Building`|Facade: owns elevators, dispatcher, floor count|

---

### 3. Class Diagram (textual)

```
Building (Facade)
  ├── numFloors
  ├── List<Elevator>
  └── Dispatcher
        └── DispatchStrategy (interface)
              ├── NearestElevatorStrategy
              └── LeastLoadedStrategy

Elevator
  ├── id
  ├── currentFloor
  ├── Direction
  ├── ElevatorState
  ├── TreeSet<Integer> upStops      (floors above to serve going up)
  ├── TreeSet<Integer> downStops    (floors below to serve going down)
  └── capacity / currentLoad

Request
  ├── floor
  └── Direction (for external requests)
```

---

### 4. Enums

```java
public enum Direction {
    UP, DOWN, IDLE
}

public enum ElevatorState {
    MOVING, STOPPED, OUT_OF_SERVICE
}
```

---

### 5. Core Classes

#### `Request.java`

```java
public class Request {
    private final int floor;
    private final Direction direction;   // IDLE for internal requests

    public Request(int floor, Direction direction) {
        this.floor = floor;
        this.direction = direction;
    }

    public int getFloor()           { return floor; }
    public Direction getDirection() { return direction; }
}
```

---

#### `Elevator.java`

The key design choice: **two sorted sets of stops** instead of one queue. Going up, the elevator serves the lowest pending stop above it first; going down, the highest pending stop below it. This is the SCAN ("elevator") algorithm, and sorted sets make "next stop" an O(log n) lookup.

```java
import java.util.TreeSet;

public class Elevator {
    private final int id;
    private final int capacity;
    private int currentLoad;
    private int currentFloor;
    private Direction direction;
    private ElevatorState state;

    private final TreeSet<Integer> upStops   = new TreeSet<>();   // floors > current, served ascending
    private final TreeSet<Integer> downStops = new TreeSet<>();   // floors < current, served descending

    public Elevator(int id, int capacity) {
        this.id = id;
        this.capacity = capacity;
        this.currentFloor = 0;
        this.direction = Direction.IDLE;
        this.state = ElevatorState.STOPPED;
    }

    /** Add a floor to this elevator's stop list. Used for both internal and assigned external requests. */
    public synchronized void addStop(int floor) {
        if (state == ElevatorState.OUT_OF_SERVICE) return;

        if (floor > currentFloor)      upStops.add(floor);
        else if (floor < currentFloor) downStops.add(floor);
        // floor == currentFloor: doors are already here, nothing to queue

        if (direction == Direction.IDLE)
            direction = floor > currentFloor ? Direction.UP : Direction.DOWN;
    }

    /** Advance the elevator by one step (one floor, or one stop). Called repeatedly by the controller. */
    public synchronized void step() {
        if (state == ElevatorState.OUT_OF_SERVICE) return;
        if (!hasPendingStops()) {
            direction = Direction.IDLE;
            state = ElevatorState.STOPPED;
            return;
        }

        // Reverse if nothing left in the current direction
        if (direction == Direction.UP && upStops.isEmpty())        direction = Direction.DOWN;
        else if (direction == Direction.DOWN && downStops.isEmpty()) direction = Direction.UP;
        else if (direction == Direction.IDLE)
            direction = upStops.isEmpty() ? Direction.DOWN : Direction.UP;

        // Move one floor toward the next stop
        state = ElevatorState.MOVING;
        currentFloor += (direction == Direction.UP) ? 1 : -1;

        // Arrived at a requested stop?
        TreeSet<Integer> stops = (direction == Direction.UP) ? upStops : downStops;
        if (stops.remove(currentFloor)) {
            state = ElevatorState.STOPPED;
            openDoors();
            closeDoors();
        }
    }

    private void openDoors()  { System.out.println("Elevator " + id + " | floor " + currentFloor + " | doors OPEN"); }
    private void closeDoors() { System.out.println("Elevator " + id + " | floor " + currentFloor + " | doors CLOSE"); }

    public synchronized boolean hasPendingStops() {
        return !upStops.isEmpty() || !downStops.isEmpty();
    }

    /** Number of floors this elevator would travel to serve the given request. Used by dispatch strategies. */
    public synchronized int estimateDistance(int floor, Direction requestDir) {
        if (direction == Direction.IDLE)
            return Math.abs(currentFloor - floor);

        // Moving toward the request in the same direction: it's "on the way"
        if (direction == Direction.UP && requestDir == Direction.UP && floor >= currentFloor)
            return floor - currentFloor;
        if (direction == Direction.DOWN && requestDir == Direction.DOWN && floor <= currentFloor)
            return currentFloor - floor;

        // Otherwise it must finish its current sweep first, then come back
        int farthest = (direction == Direction.UP)
                ? (upStops.isEmpty() ? currentFloor : upStops.last())
                : (downStops.isEmpty() ? currentFloor : downStops.first());
        return Math.abs(farthest - currentFloor) + Math.abs(farthest - floor);
    }

    public synchronized void setOutOfService(boolean out) {
        state = out ? ElevatorState.OUT_OF_SERVICE : ElevatorState.STOPPED;
        if (out) { upStops.clear(); downStops.clear(); direction = Direction.IDLE; }
    }

    public boolean addPassengers(int count) {
        if (currentLoad + count > capacity) return false;   // overload: reject
        currentLoad += count;
        return true;
    }

    public void removePassengers(int count) { currentLoad = Math.max(0, currentLoad - count); }

    public int getId()                { return id; }
    public int getCurrentFloor()      { return currentFloor; }
    public Direction getDirection()   { return direction; }
    public ElevatorState getState()   { return state; }
    public int getCurrentLoad()       { return currentLoad; }
}
```

---

### 6. Dispatch (Strategy Pattern)

#### `DispatchStrategy.java`

```java
import java.util.List;

public interface DispatchStrategy {
    Elevator selectElevator(List<Elevator> elevators, Request request);
}
```

#### `NearestElevatorStrategy.java`

```java
import java.util.Comparator;
import java.util.List;

public class NearestElevatorStrategy implements DispatchStrategy {
    @Override
    public Elevator selectElevator(List<Elevator> elevators, Request request) {
        return elevators.stream()
            .filter(e -> e.getState() != ElevatorState.OUT_OF_SERVICE)
            .min(Comparator.comparingInt(
                e -> e.estimateDistance(request.getFloor(), request.getDirection())))
            .orElseThrow(() -> new IllegalStateException("No elevator available"));
    }
}
```

#### `LeastLoadedStrategy.java`

```java
import java.util.Comparator;
import java.util.List;

public class LeastLoadedStrategy implements DispatchStrategy {
    @Override
    public Elevator selectElevator(List<Elevator> elevators, Request request) {
        return elevators.stream()
            .filter(e -> e.getState() != ElevatorState.OUT_OF_SERVICE)
            .min(Comparator.comparingInt(Elevator::getCurrentLoad))
            .orElseThrow(() -> new IllegalStateException("No elevator available"));
    }
}
```

---

### 7. Dispatcher

```java
import java.util.List;

public class Dispatcher {
    private DispatchStrategy strategy;

    public Dispatcher(DispatchStrategy strategy) {
        this.strategy = strategy;
    }

    public void setStrategy(DispatchStrategy strategy) { this.strategy = strategy; }

    public Elevator dispatch(List<Elevator> elevators, Request request) {
        Elevator chosen = strategy.selectElevator(elevators, request);
        chosen.addStop(request.getFloor());
        return chosen;
    }
}
```

---

### 8. Building (Facade)

The only class outside code talks to. It also owns the background threads that keep elevators moving.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Building {
    private final int numFloors;
    private final List<Elevator> elevators = new ArrayList<>();
    private final Dispatcher dispatcher;
    private final ExecutorService executor;
    private volatile boolean running = true;

    public Building(int numFloors, int numElevators, int capacity,
                    DispatchStrategy strategy) {
        this.numFloors = numFloors;
        this.dispatcher = new Dispatcher(strategy);
        for (int i = 0; i < numElevators; i++)
            elevators.add(new Elevator(i, capacity));
        this.executor = Executors.newFixedThreadPool(numElevators);
    }

    /** External request: someone on a floor presses UP/DOWN. */
    public void requestElevator(int floor, Direction direction) {
        validateFloor(floor);
        Elevator e = dispatcher.dispatch(elevators, new Request(floor, direction));
        System.out.println("Floor " + floor + " " + direction + " -> Elevator " + e.getId());
    }

    /** Internal request: someone inside an elevator presses a floor button. */
    public void selectFloor(int elevatorId, int floor) {
        validateFloor(floor);
        elevators.get(elevatorId).addStop(floor);
    }

    /** Start one worker thread per elevator. */
    public void start() {
        for (Elevator e : elevators) {
            executor.submit(() -> {
                while (running) {
                    e.step();
                    try { Thread.sleep(500); }          // simulates travel time per floor
                    catch (InterruptedException ex) { return; }
                }
            });
        }
    }

    public void shutdown() {
        running = false;
        executor.shutdownNow();
    }

    private void validateFloor(int floor) {
        if (floor < 0 || floor >= numFloors)
            throw new IllegalArgumentException("Invalid floor: " + floor);
    }

    public List<Elevator> getElevators() { return elevators; }
}
```

---

### 9. Main (Driver)

```java
public class Main {
    public static void main(String[] args) throws InterruptedException {
        Building building = new Building(10, 2, 8, new NearestElevatorStrategy());
        building.start();

        building.requestElevator(5, Direction.UP);     // someone on floor 5 wants to go up
        Thread.sleep(1000);
        building.requestElevator(3, Direction.DOWN);   // someone on floor 3 wants to go down
        building.selectFloor(0, 8);                    // passenger in elevator 0 presses 8

        Thread.sleep(8000);
        building.shutdown();
    }
}
```

**Sample output:**

```
Floor 5 UP -> Elevator 0
Floor 3 DOWN -> Elevator 1
Elevator 1 | floor 3 | doors OPEN
Elevator 1 | floor 3 | doors CLOSE
Elevator 0 | floor 5 | doors OPEN
Elevator 0 | floor 5 | doors CLOSE
Elevator 0 | floor 8 | doors OPEN
Elevator 0 | floor 8 | doors CLOSE
```

---

### 10. Design Patterns Used

|Pattern|Where|Why|
|---|---|---|
|**Strategy**|`DispatchStrategy`|Swap dispatch algorithm (nearest, least-loaded, zoned) without touching `Dispatcher`|
|**Facade**|`Building`|One simple entry point hiding elevators, dispatcher and threads|
|**State** (lightweight)|`ElevatorState`, `Direction`|Behavior in `step()` depends on current state|
|**SCAN algorithm**|`upStops` / `downStops`|Efficient sweeping, avoids starvation vs. plain FIFO|
|**Producer-Consumer**|Requests added by callers, consumed by each elevator's thread|Decouples request arrival from movement|

---

### 11. Extensibility Points

|What|How|
|---|---|
|**New dispatch algorithm**|Implement `DispatchStrategy` (e.g. zoned, peak-hour, energy-saving)|
|**Express / zoned elevators**|Give each `Elevator` a set of allowed floors; filter in the strategy|
|**Fire / emergency mode**|Add `EMERGENCY` state: clear stops, go to ground floor, open doors|
|**Observer for displays**|Elevator publishes floor/direction changes to floor indicator panels|
|**Door sensor / hold button**|Add door-state handling inside `openDoors()`|
|**Destination dispatch**|Replace UP/DOWN buttons with a floor keypad; dispatcher groups by destination|
|**Peak-hour behavior**|Idle elevators return to lobby, switch strategy based on time|

---

### Interview Tip

Lead with these four points:

1. **Two request types** (external vs internal) and why the dispatcher only handles external ones.
2. **SCAN with two `TreeSet`s** instead of a FIFO queue. Mention why FIFO is inefficient (it zigzags between floors).
3. **Strategy for dispatch**, since this is the part interviewers love to extend.
4. **One thread per elevator**, with `synchronized` methods on `Elevator` because dispatcher threads and the elevator's own thread touch the same state.

One thing to say out loud: the external request's _direction_ is only used to choose the elevator; once assigned, the elevator just treats it as a stop. A production version would also track the direction per stop, so an elevator doesn't pick up a "going down" passenger while sweeping up.