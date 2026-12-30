# 03. Elevator System

## 1. Problem Statement

Design a multi-floor elevator system that assigns the nearest available elevator, queues requests when all elevators are busy, manages elevator movement, and supports concurrent requests.

## 2. Clarifying Questions

- How many floors and elevators are supported?
- Can an elevator handle multiple passengers simultaneously?
- Should the nearest available elevator be assigned?
- Can an elevator pick up passengers at intermediate floors?
- What happens if all elevators are busy?
- Is the destination selected before or after entering?
- How are concurrent requests handled?

Assumptions:

- The number of floors and elevators is configurable.
- Each elevator handles one active passenger request initially.
- There are no intermediate pickups in the initial design.
- The destination is selected after entering the elevator.
- Pending requests are processed in FIFO order.
- Ties are resolved using the smallest elevator ID.

## 3. Functional Requirements

- Configure floors and elevators.
- Request an elevator from any valid floor.
- Assign the nearest available elevator.
- Queue requests when all elevators are busy.
- Select a destination after entering.
- Update elevator position, target, and status.
- Release the elevator after reaching its destination.
- Process pending requests when an elevator becomes available.
- Prevent concurrent assignment of the same elevator.

## 4. Classes and Methods

| Class | Key attributes | Methods |
|---|---|---|
| `ElevatorConfig` | `num_floors`, `num_elevators`, `elevators` | `__init__()` |
| `ElevatorAllocation` | `elevators`, `queue`, `lock` | `call_elevator()`, `release_elevator()` |
| `ElevatorTravel` | `elevators` | `travel()`, `reach()` |

All three classes reference the same elevator dictionary.

## 5. Data Structures

```python
# elevator_id: [current_floor, target_floor, status]
elevators = {
    1: [0, None, "IDLE"],
    2: [0, None, "IDLE"],
    3: [0, None, "IDLE"],
}
```

Elevator statuses:

| Status | Meaning |
|---|---|
| `IDLE` | Available for assignment |
| `MOVING_UP` | Moving to a higher floor |
| `MOVING_DOWN` | Moving to a lower floor |
| `WAITING` | At pickup floor; waiting for destination |

```python
from collections import deque
import threading

queue = deque()          # FIFO pending requests
lock = threading.Lock()  # Protects allocation and queue operations
```

A heap is unnecessary because the nearest elevator depends on the requested floor. Scanning all `M` elevators takes `O(M)`.

## 6. Core Logic

Allocate the nearest idle elevator atomically:

```python
def call_elevator(self, call_floor):
    with self.lock:
        self.queue.append(call_floor)
        request_floor = self.queue[0]

        best = (float("inf"), float("inf"))

        for elevator_id, (current, target, status) in self.elevators.items():
            if status == "IDLE":
                candidate = (abs(current - request_floor), elevator_id)
                best = min(best, candidate)

        if best[0] == float("inf"):
            return None

        _, elevator_id = best
        target = self.queue.popleft()
        current = self.elevators[elevator_id][0]

        if target > current:
            status = "MOVING_UP"
        elif target < current:
            status = "MOVING_DOWN"
        else:
            status = "WAITING"

        self.elevators[elevator_id] = [current, target, status]
        return elevator_id
```

State transitions:

```text
IDLE → MOVING_UP / MOVING_DOWN → WAITING
WAITING → MOVING_UP / MOVING_DOWN → IDLE
```

Example: an elevator at floor `0` assigned pickup at floor `3` changes from `MOVING_UP` to `WAITING`. After the passenger selects floor `7`, it becomes `MOVING_UP` again and returns to `IDLE` at floor `7`.

Reaching the pickup floor does not make the elevator available to another request.

## 7. Concurrency and Design Considerations

- Without a mutex, two callers could reserve the same idle elevator.
- The mutex must protect checking idle elevators, selecting one, reserving it, and removing the request from the queue.
- Release the mutex immediately after assignment; do not hold it during travel.
- Status changes that affect availability must use the same mutex.
- Other callers can submit requests while an elevator is travelling.

Intermediate pickup extension:

- Accept passenger direction with `call_elevator(call_floor, direction)`.
- Moving elevators may accept requests in their current direction before passing the pickup floor.
- Maintain upward stops in a min-heap and downward stops in a max-heap.
- This resembles SCAN/LOOK scheduling: serve stops in the current direction before reversing.

Example movement:

```text
Elevator at 8, moving down: pickup at 5, destination 2, original destination 0
8 → 5 → 2 → 0
```
