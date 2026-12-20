# EventHive — Event Booking Database

**Batch 8 · Assignment 3 · PostgreSQL**  
**Assignment released:** December 18, 2026  
**Submission deadlines:** 60 marks — December 20, 2026, 11:59 PM · 50 marks — December 21, 2026, 11:59 PM · 30 marks — December 22, 2026 to January 10, 2027, 11:59 PM

## Project Overview

EventHive is a PostgreSQL database for managing users, events, and ticket bookings. It supports booking history, event availability, and ticket sales and revenue reports.

## Design Considerations

- The database uses three tables: `users`, `events`, and `bookings`.
- User roles are `attendee` and `organizer`; the default role is `attendee`. Both roles can book events, but an organizer cannot book their own event.
- Event titles are not unique. Each event is identified by its ID.
- Total seats must be positive. Available seats must remain between zero and total seats, and initially equal total seats.
- Ticket prices cannot be negative and use two decimal places.
- A booking must contain at least one ticket. Its status is `confirmed` or `cancelled`, with `confirmed` as the default.
- Confirmed bookings reduce available seats. Cancellation restores seats but keeps the booking record.
- Cancelled bookings are excluded from ticket sales and revenue.
- A booking stores the total price at booking time, so later event price changes do not affect existing bookings.
- Passwords are stored as hashes. Each table has automatically populated `created_at` and `updated_at` timestamps; `updated_at` changes when a row is updated.

## Database Tables

All fields are required. Primary keys use generated IDs.

### Users

| Attribute | PostgreSQL type | Constraint |
| --- | --- | --- |
| `id` | `BIGINT` | Primary key, generated identity |
| `name` | `VARCHAR(100)` | Required |
| `email` | `VARCHAR(255)` | Unique |
| `password` | `TEXT` | Hashed password |
| `role` | `VARCHAR(20)` | Default `attendee`; only `attendee` or `organizer` |
| `created_at` | `TIMESTAMPTZ` | Default `CURRENT_TIMESTAMP` |
| `updated_at` | `TIMESTAMPTZ` | Default `CURRENT_TIMESTAMP`; refreshed on update |

### Events

| Attribute | PostgreSQL type | Constraint |
| --- | --- | --- |
| `id` | `BIGINT` | Primary key, generated identity |
| `title` | `VARCHAR(200)` | Required; not unique |
| `description` | `TEXT` | Required |
| `category` | `VARCHAR(100)` | Required |
| `date` | `TIMESTAMPTZ` | Required |
| `location` | `VARCHAR(255)` | Required |
| `total_seats` | `INTEGER` | Greater than zero |
| `available_seats` | `INTEGER` | From zero to `total_seats`; initially equals `total_seats` |
| `price` | `NUMERIC(12,2)` | Zero or greater |
| `organizer_id` | `BIGINT` | Foreign key referencing `users(id)` |
| `created_at` | `TIMESTAMPTZ` | Default `CURRENT_TIMESTAMP` |
| `updated_at` | `TIMESTAMPTZ` | Default `CURRENT_TIMESTAMP`; refreshed on update |

### Bookings

| Attribute | PostgreSQL type | Constraint |
| --- | --- | --- |
| `id` | `BIGINT` | Primary key, generated identity |
| `event_id` | `BIGINT` | Foreign key referencing `events(id)` |
| `attendee_id` | `BIGINT` | Foreign key referencing `users(id)`; user who made the booking |
| `tickets_booked` | `INTEGER` | Greater than zero |
| `total_price` | `NUMERIC(12,2)` | Zero or greater; booking-time price snapshot |
| `status` | `VARCHAR(20)` | Default `confirmed`; only `confirmed` or `cancelled` |
| `created_at` | `TIMESTAMPTZ` | Default `CURRENT_TIMESTAMP` |
| `updated_at` | `TIMESTAMPTZ` | Default `CURRENT_TIMESTAMP`; refreshed on update |

## Table Relationships

| Relationship | Forward | Reverse | Description |
| --- |:---:|:---:| --- |
| Users → Events | 1:N | N:1 | One organizer can organize multiple events; each event has one organizer. |
| Users → Bookings | 1:N | N:1 | One user can make multiple bookings; each booking belongs to one user. |
| Events → Bookings | 1:N | N:1 | One event can have multiple bookings; each booking belongs to one event. |

The `bookings` table resolves the **M:N relationship** between users and events: a user can book many events, and an event can be booked by many users.

## ERD

[View EventHive ERD](https://drive.google.com/drive/folders/1KJ2euoGNwE_tpTJrC0JNE-We1DrIPyC3?usp=sharing)

## queries.sql Explanation

The four queries are available in [`queries.sql`](./queries.sql).

### Query 1 — Booking History (`INNER JOIN`)

Joins `bookings`, `users`, and `events` to show every booking with the user's name and event details. Confirmed and cancelled bookings are included, ordered by booking ID.

**Output:** `booking_id`, `attendee_name`, `event_id`, `event_title`, `tickets_booked`, `total_price`, `status`.

### Query 2 — Events Without Booking History (`NOT EXISTS`)

Finds events with no matching booking record. Cancelled bookings still count as booking history. Results are ordered by event ID.

**Output:** `event_id`, `title`, `category`.

### Query 3 — Available Tech Events (`WHERE`)

Returns tech events with available seats and an event date on or after **February 1, 2027, 09:00 Dhaka time (UTC+06:00)**. Results are ordered by event date and ID.

**Output:** `event_id`, `title`, `available_seats`, `price`.

### Query 4 — Ticket Sales and Revenue (`GROUP BY`, `HAVING`)

Groups confirmed bookings by event and reports events with more than two confirmed bookings. It calculates confirmed booking count, tickets sold, and revenue, ordered by revenue descending and event ID ascending.

**Output:** `event_id`, `title`, `confirmed_bookings`, `tickets_sold`, `revenue`.

## Viva Video

[Open EventHive Viva Videos](https://drive.google.com/drive/folders/1KJ2euoGNwE_tpTJrC0JNE-We1DrIPyC3?usp=sharing)

## Conclusion

EventHive models users, events, and bookings through three related tables. Its design preserves booking history, manages seat availability, and records booking-time prices. The SQL reports provide the required booking, event, ticket sales, and revenue information.
