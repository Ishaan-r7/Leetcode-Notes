01. Parking Lot
1. Problem Statement
Design a multi-floor parking lot that supports different vehicle types, assigns the nearest available parking spot, generates entry tickets, and calculates parking fees upon exit.
2. Clarifying Questions
- How many floors and spots are supported?
- Which vehicle types are supported?
- Does the system assign spots or does the user choose?
- How is parking cost calculated?
- How are tickets validated during exit?
- Can multiple vehicles enter simultaneously?
3. Functional Requirements
- Configure floors and parking spots by vehicle type.
- Assign the nearest available compatible spot.
- Reject entry if no compatible spot is available.
- Generate a ticket containing vehicle number, type, spot ID, and entry time.
- Validate tickets and calculate duration-based fees during exit.
- Release the spot after successful payment.
4. Classes and Methods
Class	Key attributes	Methods
ParkingInfra	parking	configureParking(), configureSpots()
ParkingAllocation	available, locks	assignSpot(), releaseSpot(), checkAvailability()
ParkingTicket	tickets, ticket_counter	generateTicket(), getTicket()
ParkingValidation	tickets, hourly_rates	validateTicket(), calculatePayment(), exit()


5. Data Structures
# Permanent infrastructure
parking = {
    1: {"car": [101, 102, 103], "bike": [104, 105]},
    2: {"car": [201, 202], "bike": [203, 204]},
}

# Available spots: one min-heap per vehicle type.
# (floor, spot_id) gives nearest-floor/spot ordering.
available = {
    "car": [(1, 101), (1, 102), (1, 103), (2, 201), (2, 202)],
    "bike": [(1, 104), (1, 105), (2, 203), (2, 204)],
}

# Active tickets, indexed by ticket ID.
tickets = {
    1: {
        "vehicle_no": "ABC123",
        "vehicle_type": "car",
        "floor": 1,
        "spot_id": 101,
        "entry_time": timestamp,
    }
}
6. Core Logic
Build one min-heap per vehicle type from the nested infrastructure dictionary:
import heapq
from collections import defaultdict

available = defaultdict(list)

for floor, spots_by_type in parking.items():
    for vehicle_type, spot_ids in spots_by_type.items():
        for spot_id in spot_ids:
            available[vehicle_type].append((floor, spot_id))

for heap in available.values():
    heapq.heapify(heap)
Entry:
if not available[vehicle_type]:
    return "Parking Full"

floor, spot_id = heapq.heappop(available[vehicle_type])
# Generate a ticket and store vehicle, spot, and entry details.
Exit:
# Validate ticket and calculate duration-based payment.
if payment_succeeded:
    heapq.heappush(available[vehicle_type], (floor, spot_id))
    del tickets[ticket_id]
7. Concurrency and Design Considerations
- Use one mutex per vehicle-type heap to prevent double allocation.
- The availability check and heappop() must be atomic.
- Use a persistent, synchronized counter for unique ticket IDs.
- Heap construction: O(n).
- Spot assignment and release: O(log n).
- Keep infrastructure, allocation, ticketing, and exit validation separate for SRP.
