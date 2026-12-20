# EventHive — Database Design & SQL Queries

**Batch 8 · Assignment 3 · PostgreSQL**

## Project Overview

EventHive is a PostgreSQL database project for an event-booking platform. It stores user accounts, events, and ticket bookings, and supports reports that help an organizer understand booking history, event availability, ticket sales, and revenue.

The design covers three important booking rules: one booking can reserve multiple tickets, cancelling a booking releases the reserved seats without deleting its history, and each booking keeps the ticket price that applied when it was created.

## Design Considerations

- The database has three tables: `users`, `events`, and `bookings`.
- A user can be an `attendee` or an `organizer`. The default role is `attendee`, and both roles can book events.
- An organizer can organize multiple events, but cannot book an event that they organize.
- Event titles are not unique. Two different events may have the same title, so reports identify events by their IDs.
- Every event starts with all its seats available. Its capacity must be positive, and its available seats must remain between zero and the total capacity.
- Ticket prices may be zero but cannot be negative. Monetary values use `NUMERIC(12,2)`.
- A booking contains at least one ticket. A new booking starts as `confirmed` and can later become `cancelled`.
- A confirmed booking reserves seats. Cancelling it restores those seats, while the booking record remains in the database.
- Cancelled bookings are included in booking history but excluded from ticket-sales and revenue calculations.
- A booking's `total_price` is calculated from the ticket price at booking time. Later changes to an event's price do not change earlier booking totals.
- Passwords are stored as hashes, not as plain-text passwords.
- All three tables have automatically populated `created_at` and `updated_at` timestamps. The `updated_at` value is refreshed whenever a row changes.
- SQL keywords are written in uppercase, and short table aliases are used to keep the queries readable.

---

## Database Tables

The tables below show the fields, suggested PostgreSQL data types, and the main rules required by the assignment. All listed fields are required (`NOT NULL`).

### Users Table

Stores attendee and organizer accounts.

| Field | PostgreSQL type | Rules |
| --- | --- | --- |
| `id` | `BIGINT` | Primary key; generated identity |
| `name` | `VARCHAR(100)` | Required |
| `email` | `VARCHAR(255)` | Required; unique |
| `password` | `TEXT` | Required; hashed password |
| `role` | `VARCHAR(20)` | Required; default `attendee`; must be `attendee` or `organizer` |
| `created_at` | `TIMESTAMPTZ` | Required; default `CURRENT_TIMESTAMP` |
| `updated_at` | `TIMESTAMPTZ` | Required; default `CURRENT_TIMESTAMP`; refreshed on update |

### Events Table

Stores event information, seat capacity, ticket price, and the organizer responsible for each event.

| Field | PostgreSQL type | Rules |
| --- | --- | --- |
| `id` | `BIGINT` | Primary key; generated identity |
| `title` | `VARCHAR(200)` | Required; not unique because different events may share a title |
| `description` | `TEXT` | Required |
| `category` | `VARCHAR(100)` | Required |
| `date` | `TIMESTAMPTZ` | Required; event date and time |
| `location` | `VARCHAR(255)` | Required |
| `total_seats` | `INTEGER` | Required; must be greater than zero |
| `available_seats` | `INTEGER` | Required; must be between zero and `total_seats`; starts equal to `total_seats` |
| `price` | `NUMERIC(12,2)` | Required; must be zero or greater |
| `organizer_id` | `BIGINT` | Required; foreign key referencing `users(id)`; referenced user must have the organizer role |
| `created_at` | `TIMESTAMPTZ` | Required; default `CURRENT_TIMESTAMP` |
| `updated_at` | `TIMESTAMPTZ` | Required; default `CURRENT_TIMESTAMP`; refreshed on update |

### Bookings Table

Stores every booking and connects a user to an event. A user may book the same event more than once.

| Field | PostgreSQL type | Rules |
| --- | --- | --- |
| `id` | `BIGINT` | Primary key; generated identity |
| `event_id` | `BIGINT` | Required; foreign key referencing `events(id)` |
| `attendee_id` | `BIGINT` | Required; foreign key referencing `users(id)` |
| `tickets_booked` | `INTEGER` | Required; must be greater than zero |
| `total_price` | `NUMERIC(12,2)` | Required; zero or greater; saved as the booking-time price total |
| `status` | `VARCHAR(20)` | Required; default `confirmed`; must be `confirmed` or `cancelled` |
| `created_at` | `TIMESTAMPTZ` | Required; default `CURRENT_TIMESTAMP` |
| `updated_at` | `TIMESTAMPTZ` | Required; default `CURRENT_TIMESTAMP`; refreshed on update |

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
| --- |:---:|:---:| --- |
| User → Events | 1:N | N:1 | An organizer can organize zero or more events. Each event has exactly one organizer. |
| User → Bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to exactly one user. |
| Event → Bookings | 1:N | N:1 | An event can receive zero or more bookings. Each booking refers to exactly one event. |
| Users ↔ Events (attendance) | M:N | M:N | A user can book many events, and an event can have bookings from many users. The `bookings` table resolves this relationship and stores booking details. |

The organizer relationship is separate from attendance. `events.organizer_id` identifies the event organizer, while `bookings.attendee_id` identifies the user who made a booking.

---

## ERD

The ERD shows all three tables, their fields and data types, primary and foreign keys, constraints, and the three labelled one-to-many relationships. It also shows how `bookings` resolves the many-to-many attendance relationship.

[Open the EventHive ERD and viva folder](https://drive.google.com/drive/folders/1KJ2euoGNwE_tpTJrC0JNE-We1DrIPyC3?usp=sharing)

The diagram is shared in the Google Drive folder above. The folder and ERD should be accessible to viewers using the link.

---

## queries.sql Explanation

All four PostgreSQL queries are in [`queries.sql`](./queries.sql), in the order required by the assignment. Each query is labelled with a comment.

### Query 1: INNER JOIN

**Requirement:**  
Show every booking with the attendee's name, event title, ticket quantity, original booking total, and status. Include cancelled bookings and sort by booking ID in ascending order.

**Explanation:**  
The query starts with `bookings` and uses `INNER JOIN` to connect it to `users` through `attendee_id` and to `events` through `event_id`. The joins retrieve the name of the user who made the booking and the title of the booked event. There is no status filter, so both confirmed and cancelled bookings are included. The original `total_price` is selected from the booking record rather than recalculated from the event's current price. `ORDER BY b.id ASC` returns the booking history from the lowest ID to the highest.

**Required output columns:** `booking_id`, `attendee_name`, `event_id`, `event_title`, `tickets_booked`, `total_price`, `status`.

### Query 2: NOT EXISTS

**Requirement:**  
Find events that have never received a booking. An event with only cancelled bookings must not appear in this report.

**Explanation:**  
The outer query reads the events table. For each event, the subquery checks whether any row in `bookings` refers to that event. `NOT EXISTS` keeps an event only when no matching booking row is found. The subquery does not filter by booking status, which is important: a cancelled booking is still part of the event's booking history. The result is ordered by event ID in ascending order.

**Required output columns:** `event_id`, `title`, `category`.

### Query 3: WHERE and ORDER BY

**Requirement:**  
List events in the `tech` category that have at least one available seat and start on or after 1 February 2027 at 09:00 in Dhaka. The cutoff is fixed, not based on the day the query is run.

**Explanation:**  
The `WHERE` clause filters the events. The category must equal `tech`, available seats must be greater than zero, and the event date must be greater than or equal to `TIMESTAMPTZ '2027-02-01 09:00:00+06'`. The comparison is inclusive, so an event starting exactly at the cutoff is included. `ORDER BY date ASC, id ASC` sorts by event start time first and event ID second.

**Required output columns:** `event_id`, `title`, `available_seats`, `price`.

### Query 4: GROUP BY, HAVING, COUNT and SUM

**Requirement:**  
Show events with more than two confirmed bookings, including the number of confirmed bookings, total tickets sold, and revenue from confirmed bookings. Keep events with the same title separate.

**Explanation:**  
The `WHERE` clause first removes cancelled bookings, so only confirmed bookings reach the aggregation. `GROUP BY e.id, e.title` creates a separate group for each event. Grouping by the event ID is important because two different events can share the same title. `COUNT(b.id)` calculates the number of confirmed bookings, while `SUM(b.tickets_booked)` calculates tickets sold and `SUM(b.total_price)` calculates revenue. `HAVING COUNT(b.id) > 2` keeps only events with more than two confirmed bookings. Finally, `ORDER BY revenue DESC, event_id ASC` puts the highest revenue first and uses the smaller event ID to break ties.

**Required output columns:** `event_id`, `title`, `confirmed_bookings`, `tickets_sold`, `revenue`.

---

## Key Features

- Three related PostgreSQL tables with primary keys and foreign keys.
- Unique user emails and validated user roles.
- Event capacity and available-seat range constraints.
- Ticket prices and booking totals stored with two decimal places.
- Booking-time price snapshots that preserve historical totals.
- Seat reservation on confirmation and seat restoration on cancellation.
- Booking history retained after cancellation.
- Revenue reports that exclude cancelled bookings.
- Four queries covering `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`.

## Sample Data Check

The official sample dataset is provided in the assignment's [QUERY.md](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/QUERY.md). It is the reference for checking the output column names, values, and sorting order.

Expected row counts from that sample:

| Query | Expected rows |
| --- | ---: |
| Query 1 — Booking history | 15 |
| Query 2 — Events with no booking history | 2 |
| Query 3 — Available tech events | 2 |
| Query 4 — Ticket sales and revenue | 3 |

Run the queries against the sample data and compare the results with the official expected output before submission.

---

## Viva Video

The viva submission folder is shared below:

[Open the EventHive ERD and viva folder](https://drive.google.com/drive/folders/1KJ2euoGNwE_tpTJrC0JNE-We1DrIPyC3?usp=sharing)

The assignment has four viva questions:

1. **Primary keys:** What is a primary key? What properties must it have, and why do they matter when identifying a row?
2. **Foreign keys:** What is a foreign key? How does it help maintain valid relationships between tables?
3. **Filtering:** How do `WHERE` and `HAVING` differ? Explain what each clause filters and when it applies in a grouped query.
4. **Joins:** How do `INNER JOIN` and `LEFT JOIN` differ? Explain what each returns when a row in the left table has no match in the right table.

**Recording checklist:**
- Keep your face visible throughout each answer.
- Do not share your screen.
- Say the question number before each answer.
- Answer all four questions in Bangla or English (English is preferable).
- Keep each answer between 2 and 4 minutes. Check the duration of each answer separately.
- Make sure the Google Drive folder is accessible to anyone with the link.

---

## Conclusion

EventHive models the relationship between users, organizers, events, and bookings in PostgreSQL. Its design keeps booking history reliable when reservations are cancelled or event prices change, while the four SQL reports provide the required views of booking activity, event availability, ticket sales, and revenue.

## Assignment References

- [Assignment requirements](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/README.md)
- [Sample data and expected results](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/QUERY.md)
- [Submission guide](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/SUBMISSION-GUIDE.md)
- [Official demo submission](https://github.com/Apollo-Level2-Web-Dev/B8A3/tree/main/demo-submission)
