# EventHive — Database Design & SQL Queries

**Batch 8 · Assignment 3 · PostgreSQL**

EventHive is a simple event-booking database. It keeps information about users, events, and ticket bookings, and supports reports for booking history, event availability, ticket sales, and revenue.

## Database structure

The database has three tables:

- **users** stores attendee and organizer accounts. The `role` column identifies each user's role.
- **events** stores event details, including its date, location, seat capacity, available seats, ticket price, and organizer.
- **bookings** records which user booked which event, how many tickets were requested, the original booking total, and the booking status.

## Relationships

- **Users → Events (1:N):** One organizer can organize multiple events. Each event belongs to one organizer through `events.organizer_id`.
- **Users → Bookings (1:N):** One user can make multiple bookings. Each booking belongs to one user through `bookings.attendee_id`.
- **Events → Bookings (1:N):** One event can have multiple bookings. Each booking refers to one event through `bookings.event_id`.

The `bookings` table connects users and events, resolving the many-to-many relationship between attendees and events. The organizer relationship is separate: an organizer owns an event, while a booking records a user's attendance reservation.

## Business rules covered by the design

- An event has a positive seat capacity, and its available seats cannot be below zero or above its total capacity.
- Ticket prices and booking totals use `NUMERIC` with two decimal places. Prices cannot be negative.
- A booking must contain at least one ticket and can be either `confirmed` or `cancelled`.
- Confirmed bookings reserve seats. Cancelling a booking releases those seats, but the booking stays in the history.
- Cancelled bookings are excluded from ticket sales and revenue reports.
- Each booking keeps the total calculated at booking time, so a later event price change does not rewrite an earlier booking total.
- Organizers can book events organized by someone else, but cannot book their own events.

## SQL reports

The [`queries.sql`](./queries.sql) file contains the four required PostgreSQL queries, in assignment order:

1. Booking history, including cancelled bookings.
2. Events that have never had a booking.
3. Available tech events on or after the fixed Dhaka-time cutoff.
4. Confirmed ticket sales and revenue for events with more than two confirmed bookings.

The column aliases and sorting rules follow the assignment's expected output.

## Checking the queries

Create the three tables in PostgreSQL and load the sample dataset from the official assignment query guide. Then run `queries.sql` and compare the results with the expected output.

## Assignment references

- [Assignment requirements](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/README.md)
- [Sample data and expected results](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/QUERY.md)
- [Submission guide](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/SUBMISSION-GUIDE.md)
