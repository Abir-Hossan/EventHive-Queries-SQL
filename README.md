# EventHive — Database Design & SQL Queries

**Batch 8 · Assignment 3 · PostgreSQL**

EventHive is a database design exercise for an event-booking platform. It models user accounts, organized events, and ticket bookings, then uses SQL reports to review booking history, event availability, ticket sales, and revenue.

The database is built around three related tables: `users`, `events`, and `bookings`. The design accounts for multiple tickets in one booking, cancellations that return seats, and booking totals that must remain unchanged when an event's price changes later.

## Database structure

| Table | Purpose |
| --- | --- |
| `users` | Stores attendee and organizer accounts, including each user's role. |
| `events` | Stores event details, capacity, available seats, ticket price, and the organizer responsible for the event. |
| `bookings` | Records which user booked which event, the number of tickets, the original booking total, and the booking status. |

## Relationships

The database has three one-to-many relationships:

1. **Users → Events (1:N):** One organizer can organize zero or many events. Each event belongs to exactly one organizer through `events.organizer_id`.
2. **Users → Bookings (1:N):** One user can make zero or many bookings. Each booking belongs to exactly one user through `bookings.attendee_id`.
3. **Events → Bookings (1:N):** One event can receive zero or many bookings. Each booking refers to exactly one event through `bookings.event_id`.

The `bookings` table resolves the many-to-many relationship between users and events. A user can book multiple events, and an event can have bookings from multiple users. The organizer relationship is separate from the attendee-booking relationship.

## Main business rules

- Every event has a positive seat capacity and starts with all seats available.
- Available seats must stay between zero and the event's total capacity.
- Ticket prices and booking totals use `NUMERIC(12,2)`. A ticket price may be zero but cannot be negative.
- A booking must contain at least one ticket. Its status is either `confirmed` or `cancelled`, and a new booking starts as `confirmed`.
- A confirmed booking reserves the requested seats. Cancelling it releases those seats while keeping the booking in the history.
- Cancelled bookings remain visible in booking history but are excluded from ticket-sales and revenue reports.
- The booking total is calculated from the ticket price at the time of booking. Later event price changes do not change earlier booking totals.
- Both attendees and organizers can book events, but an organizer cannot book their own event.
- All three tables have `created_at` and `updated_at` timestamps. The `updated_at` value is refreshed when a row changes.

## SQL reports

The four PostgreSQL queries are in [`queries.sql`](./queries.sql), in the order required by the assignment.

| Query | Report | What it checks |
| --- | --- | --- |
| 1 | Booking history | Uses `INNER JOIN` across all three tables. Includes confirmed and cancelled bookings and sorts by booking ID. |
| 2 | Events with no booking history | Uses `NOT EXISTS`. An event with only cancelled bookings still has booking history. |
| 3 | Available tech events | Filters the `tech` category, requires at least one available seat, and uses the fixed cutoff `2027-02-01 09:00:00+06`. |
| 4 | Ticket sales and revenue | Counts confirmed bookings only, includes events with more than two confirmed bookings, and groups by event ID so events with the same title remain separate. |

The output aliases and sorting rules are written to match the assignment's expected results.

## Running and checking the queries

1. Create a PostgreSQL database.
2. Create the `users`, `events`, and `bookings` tables according to the database design and constraints.
3. Load the sample dataset from the official assignment query guide.
4. Run the statements in [`queries.sql`](./queries.sql).
5. Compare the output columns, values, and row order with the official expected results.

The sample dataset should produce 15 rows for Query 1, 2 rows for Query 2, 2 rows for Query 3, and 3 rows for Query 4.

## Submission links

The shared Google Drive folder below is provided for both the ERD diagram and the viva submission. The ERD should be available for viewer access, and the folder should contain the viva recording(s).

| Deliverable | Link |
| --- | --- |
| GitHub repository | [EventHive-Queries-SQL](https://github.com/Abir-Hossan/EventHive-Queries-SQL) |
| ERD diagram | [Open the EventHive ERD and viva folder](https://drive.google.com/drive/folders/1KJ2euoGNwE_tpTJrC0JNE-We1DrIPyC3?usp=sharing) |
| Viva video | [Open the EventHive ERD and viva folder](https://drive.google.com/drive/folders/1KJ2euoGNwE_tpTJrC0JNE-We1DrIPyC3?usp=sharing) |

**Viva recording checklist:** Keep your face visible, do not share your screen, and make sure each of the four answers is between 2 and 4 minutes. Check that the Drive folder is accessible to anyone with the link before submitting.

## Assignment references

- [Assignment requirements](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/README.md)
- [Sample data and expected results](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/QUERY.md)
- [Submission guide](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/SUBMISSION-GUIDE.md)
