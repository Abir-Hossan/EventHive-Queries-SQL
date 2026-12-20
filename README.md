# EventHive — Database Design & SQL Queries

**Batch 8 · Assignment 3 · PostgreSQL**

## Project Overview

EventHive is a PostgreSQL database project for an event-booking platform. It stores user accounts, events, and ticket bookings. The database supports reports for booking history, events with no booking history, available tech events, ticket sales, and revenue.

The design follows three important rules: one booking can include multiple tickets, cancelling a booking returns the seats but keeps the booking record, and a booking keeps the ticket price that applied when it was created.

---

## Design Considerations

- The database has three tables: `users`, `events`, and `bookings`.
- A user can have the role `attendee` or `organizer`. The default role is `attendee`, and both roles can book tickets.
- An organizer can organize events but cannot book an event that they organize.
- Event titles are not unique. Different events may have the same title, so reports use the event ID to identify each event.
- Every event starts with all seats available. The total capacity must be positive, and available seats must stay between zero and the total capacity.
- Ticket prices can be zero but cannot be negative. Monetary values use `NUMERIC(12,2)`.
- A booking must contain at least one ticket. Its status is either `confirmed` or `cancelled`, and a new booking starts as `confirmed`.
- A confirmed booking reserves seats. Cancelling it returns those seats, but the booking stays in the booking history.
- Cancelled bookings are included in booking history but are not counted in ticket sales or revenue.
- The booking total is calculated using the ticket price at booking time. A later event price change does not change an earlier booking total.
- Passwords are stored as hashes, not as plain text.
- All three tables have automatically populated `created_at` and `updated_at` timestamps. The `updated_at` value is refreshed whenever a row changes.
- SQL keywords are written in uppercase, and table aliases are used to keep the queries readable.

---

## Database Tables

All listed fields are required (`NOT NULL`). The tables below show the PostgreSQL data types and the main constraints used in the design.

### Users Table

Stores attendee and organizer accounts.

| Field | PostgreSQL type | Rules |
| --- | --- | --- |
| `id` | `BIGINT` | Primary key; generated identity |
| `name` | `VARCHAR(100)` | Required |
| `email` | `VARCHAR(255)` | Required; unique |
| `password` | `TEXT` | Required; hashed password |
| `role` | `VARCHAR(20)` | Default `attendee`; allowed values: `attendee`, `organizer` |
| `created_at` | `TIMESTAMPTZ` | Default `CURRENT_TIMESTAMP` |
| `updated_at` | `TIMESTAMPTZ` | Default `CURRENT_TIMESTAMP`; refreshed on update |

### Events Table

Stores event information, seat capacity, ticket price, and the organizer responsible for the event.

| Field | PostgreSQL type | Rules |
| --- | --- | --- |
| `id` | `BIGINT` | Primary key; generated identity |
| `title` | `VARCHAR(200)` | Required; not unique because event titles may repeat |
| `description` | `TEXT` | Required |
| `category` | `VARCHAR(100)` | Required |
| `date` | `TIMESTAMPTZ` | Required; event date and time |
| `location` | `VARCHAR(255)` | Required |
| `total_seats` | `INTEGER` | Must be greater than zero |
| `available_seats` | `INTEGER` | Must be between zero and `total_seats`; starts equal to `total_seats` |
| `price` | `NUMERIC(12,2)` | Must be zero or greater |
| `organizer_id` | `BIGINT` | Foreign key referencing `users(id)`; the user must have the organizer role |
| `created_at` | `TIMESTAMPTZ` | Default `CURRENT_TIMESTAMP` |
| `updated_at` | `TIMESTAMPTZ` | Default `CURRENT_TIMESTAMP`; refreshed on update |

### Bookings Table

Stores each booking and connects a user with an event. A user can book the same event more than once.

| Field | PostgreSQL type | Rules |
| --- | --- | --- |
| `id` | `BIGINT` | Primary key; generated identity |
| `event_id` | `BIGINT` | Foreign key referencing `events(id)` |
| `attendee_id` | `BIGINT` | Foreign key referencing `users(id)`; identifies the user who made the booking |
| `tickets_booked` | `INTEGER` | Must be greater than zero |
| `total_price` | `NUMERIC(12,2)` | Zero or greater; saved as the booking-time total |
| `status` | `VARCHAR(20)` | Default `confirmed`; allowed values: `confirmed`, `cancelled` |
| `created_at` | `TIMESTAMPTZ` | Default `CURRENT_TIMESTAMP` |
| `updated_at` | `TIMESTAMPTZ` | Default `CURRENT_TIMESTAMP`; refreshed on update |

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
| --- |:---:|:---:| --- |
| User → Events | 1:N | N:1 | One organizer can organize zero or more events. Each event belongs to one organizer. |
| User → Bookings | 1:N | N:1 | One user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings | 1:N | N:1 | One event can receive zero or more bookings. Each booking is for one event. |

**Attendance is M:N.** A user can book many events, and an event can have bookings from many users. The `bookings` table resolves this many-to-many relationship and stores the extra details, such as ticket quantity, total price, and status. The organizer relationship is separate from the booking relationship.

---

## ERD

The Entity Relationship Diagram must show the three tables, their fields and PostgreSQL data types, primary keys, foreign keys, constraints, and the labelled relationships above.

**ERD link:** [Open the EventHive ERD Google Drive folder](https://drive.google.com/drive/folders/1KJ2euoGNwE_tpTJrC0JNE-We1DrIPyC3?usp=sharing)

This is the same shared folder used for the Viva videos. Make sure the EventHive ERD file is inside this folder and that the folder is accessible to anyone with the link.

> Assignment note: the instructions specifically request a public DrawSQL view link. This Google Drive folder link is included as requested, but it may not satisfy that separate DrawSQL-link requirement.

---

## queries.sql Explanation

All four PostgreSQL queries are in [`queries.sql`](./queries.sql), in the required order. Each query is labelled with a comment.

### Query 1: INNER JOIN

**Requirement:**  
Show every booking with the attendee's name, event ID and title, ticket quantity, original booking total, and status. Include cancelled bookings and sort by booking ID from lowest to highest.

**Explanation:**  
The query joins `bookings` to `users` using `attendee_id`, then joins `events` using `event_id`. These joins return the user and event details for each booking. There is no status filter, so confirmed and cancelled bookings both appear. The query selects the saved `total_price` from the booking record, not a value recalculated from the event's current price. `ORDER BY b.id ASC` sorts the booking history by booking ID.

**Required output columns:** `booking_id`, `attendee_name`, `event_id`, `event_title`, `tickets_booked`, `total_price`, `status`.

### Query 2: NOT EXISTS

**Requirement:**  
Find events that have never received a booking. An event with only cancelled bookings still has booking history.

**Explanation:**  
For each event, the subquery checks whether a row exists in `bookings` with the same `event_id`. `NOT EXISTS` returns the event only when no matching booking is found. The subquery does not check booking status, because a cancelled booking still counts as booking history. The final result is sorted by event ID in ascending order.

**Required output columns:** `event_id`, `title`, `category`.

### Query 3: WHERE and ORDER BY

**Requirement:**  
Find tech events with at least one available seat that start on or after 1 February 2027 at 09:00 in Dhaka. The cutoff is fixed.

**Explanation:**  
The `WHERE` clause checks three conditions: the category must be `tech`, available seats must be greater than zero, and the event date must be on or after `2027-02-01 09:00:00+06`. The comparison includes an event that starts exactly at the cutoff. `ORDER BY date ASC, id ASC` sorts by event start time first and event ID second.

**Required output columns:** `event_id`, `title`, `available_seats`, `price`.

### Query 4: GROUP BY, HAVING, COUNT and SUM

**Requirement:**  
Show events with more than two confirmed bookings, including the number of confirmed bookings, tickets sold, and revenue. Keep events with the same title separate.

**Explanation:**  
The `WHERE` clause removes cancelled bookings before the totals are calculated. `GROUP BY e.id, e.title` creates a separate group for each event. Grouping by ID is important because different events can share the same title. `COUNT(b.id)` counts confirmed bookings, `SUM(b.tickets_booked)` adds the tickets sold, and `SUM(b.total_price)` calculates revenue from the saved booking totals. `HAVING COUNT(b.id) > 2` keeps only events with more than two confirmed bookings. The result is sorted by revenue from highest to lowest, then by event ID from lowest to highest.

**Required output columns:** `event_id`, `title`, `confirmed_bookings`, `tickets_sold`, `revenue`.

---

## Key Features

- Three related PostgreSQL tables with primary keys and foreign keys.
- Unique email addresses and checked user roles.
- Event capacity and available-seat range checks.
- Ticket prices and booking totals stored with two decimal places.
- Booking-time price snapshots that preserve earlier totals.
- Seat reservation for confirmed bookings and seat restoration after cancellation.
- Booking history retained after cancellation.
- Cancelled bookings excluded from ticket sales and revenue.
- Four reports using `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`.

---

## Sample Data Check

Use the official sample dataset in [`QUERY.md`](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/QUERY.md) to check the output columns, values, and sorting order.

| Query | Expected rows |
| --- | ---: |
| Query 1 — Booking history | 15 |
| Query 2 — Events with no booking history | 2 |
| Query 3 — Available tech events | 2 |
| Query 4 — Ticket sales and revenue | 3 |

Compare the results with the official expected output. The queries should also work when the data changes.

---

## Viva Video

**Viva video folder:** [Open the Google Drive folder](https://drive.google.com/drive/folders/1KJ2euoGNwE_tpTJrC0JNE-We1DrIPyC3?usp=sharing)

The assignment asks for answers to these four questions:

1. **Primary keys:** What is a primary key? What properties must it have, and why do they matter when identifying a row?
2. **Foreign keys:** What is a foreign key? How does it help maintain valid relationships between tables?
3. **Filtering:** How do `WHERE` and `HAVING` differ? Explain what each clause filters and when it applies in a grouped query.
4. **Joins:** How do `INNER JOIN` and `LEFT JOIN` differ? Explain what each returns when a row in the left table has no match in the right table.

**Recording checklist:**

- Keep your face visible throughout each answer.
- Do not share your screen.
- Say the question number before each answer.
- Answer all four questions in Bangla or English. English is preferred.
- Keep each answer between 2 and 4 minutes. Check each answer's duration separately.
- If you record four separate videos, label them with their question numbers and keep them in the shared folder.
- Set the Google Drive folder to **Anyone with the link** and check that it opens without an access request.

---

## Conclusion

EventHive uses three related PostgreSQL tables to manage users, events, and bookings. The design keeps seat availability and booking history consistent when a booking is cancelled, and it preserves the original price paid when an event's price changes later. The four SQL reports show how joins, existence checks, filtering, and grouping can answer the organizer's questions.

## Assignment References

- [Assignment requirements](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/README.md)
- [Sample data and expected results](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/QUERY.md)
- [Submission guide](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/SUBMISSION-GUIDE.md)
- [Official demo submission](https://github.com/Apollo-Level2-Web-Dev/B8A3/tree/main/demo-submission)
