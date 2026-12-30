# 02. Movie Ticket Booking System

## 1. Problem Statement

Design a movie ticket booking system that lets users search for movies, select shows, reserve multiple seats, complete payment, and generate tickets while preventing double booking.

## 2. Clarifying Questions

- Who configures theatres, screens, and shows?
- Can shows overlap across screens?
- How does the user search for movies?
- Can multiple seats be booked together?
- How are concurrent booking requests handled?
- Is payment implementation required?
- What details should the ticket contain?

## 3. Functional Requirements

- Search movies by movie name and city.
- Display theatres, screens, and show timings.
- Display available, reserved, and booked seats.
- Allow users to select multiple seats.
- Support all-or-nothing seat reservations.
- Temporarily reserve seats during payment.
- Release seats after payment failure or reservation expiry.
- Generate tickets after successful payment.
- Prevent double booking.

Out of scope: theatre administration, show scheduling, payment gateway implementation, UI, and email notifications.

## 4. Classes and Methods

| Class | Key attributes | Methods |
|---|---|---|
| `MovieSearch` | `shows` | `retrieveShows(movie_name, city)` |
| `SeatAllocation` | `shows`, `locks`, `reservations` | `getAvailableSeats()`, `reserveSeats()`, `confirmBooking()`, `releaseSeats()` |
| `Payment` | `payment_gateway` | `transaction(reservation_id, amount)` |
| `TicketGeneration` | `tickets` | `generateTicket(booking_id)` |

## 5. Data Structures

```python
shows = {
    101: {
        "movie": "Interstellar",
        "city": "New York",
        "theater": "AMC",
        "screen": 2,
        "timing": "6 PM",
        "seats": {
            "A1": "AVAILABLE",
            "A2": "RESERVED",
            "A3": "BOOKED",
        },
    }
}

reservations = {
    501: {
        "user_id": 1,
        "show_id": 101,
        "seats": ["A2"],
        "expires_at": timestamp,
    }
}

tickets = {
    1001: {
        "user_id": 2,
        "show_id": 101,
        "seats": ["A3"],
        "amount": 15,
    }
}
```

Use `show_id` to retrieve movie, theatre, screen, and timing instead of duplicating them across dictionaries.

## 6. Core Logic

Booking workflow:

```text
Search Movie → Select Show → Display Seats → Reserve Seats
→ Payment → Confirm Booking → Generate Ticket
```

Reserve all selected seats atomically:

```python
def reserveSeats(self, show_id, selected, user_id):
    with self.locks[show_id]:
        seats = self.shows[show_id]["seats"]

        if any(seats.get(seat) != "AVAILABLE" for seat in selected):
            return False

        for seat in selected:
            seats[seat] = "RESERVED"

        # Create a reservation with user ID and expiry.
        return True
```

Seat state transitions:

```text
AVAILABLE → RESERVED → BOOKED
                  └── Payment failure / expiry → AVAILABLE
```

## 7. Concurrency and Design Considerations

- Use one mutex per show in a single-process system.
- Check and reserve all selected seats atomically.
- Release the mutex before starting payment.
- Give reservations a five-minute expiry.
- Confirmation and expiry operations must also acquire the show mutex.
- Per-show locking is coarse-grained but avoids partial multi-seat reservations.
- Per-seat locking is finer-grained but can introduce deadlocks and partial reservations.
- Distributed systems can use database transactions and row-level locking.
- Reserving `k` seats: `O(k)`.
- Keep search, allocation, payment, and ticket generation separate for SRP.
