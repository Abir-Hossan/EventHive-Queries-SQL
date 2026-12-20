# EventHive — Event Booking Database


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

[View EventHive ERD in DrawSQL](https://drawsql.app/draw?driver=pgsql#ddl=CREATE%20TABLE%20users%20(%0A%20%20id%20BIGINT%20GENERATED%20BY%20DEFAULT%20AS%20IDENTITY%20PRIMARY%20KEY%2C%0A%20%20name%20VARCHAR(100)%20NOT%20NULL%2C%0A%20%20email%20VARCHAR(255)%20NOT%20NULL%20UNIQUE%2C%0A%20%20password%20TEXT%20NOT%20NULL%2C%0A%20%20role%20VARCHAR(20)%20NOT%20NULL%20DEFAULT%20'attendee'%2C%0A%20%20created_at%20TIMESTAMPTZ%20NOT%20NULL%20DEFAULT%20CURRENT_TIMESTAMP%2C%0A%20%20updated_at%20TIMESTAMPTZ%20NOT%20NULL%20DEFAULT%20CURRENT_TIMESTAMP%2C%0A%20%20CONSTRAINT%20users_role_check%20CHECK%20(role%20IN%20('attendee'%2C%20'organizer'))%0A)%3B%0ACREATE%20TABLE%20events%20(%0A%20%20id%20BIGINT%20GENERATED%20BY%20DEFAULT%20AS%20IDENTITY%20PRIMARY%20KEY%2C%0A%20%20title%20VARCHAR(200)%20NOT%20NULL%2C%0A%20%20description%20TEXT%20NOT%20NULL%2C%0A%20%20category%20VARCHAR(100)%20NOT%20NULL%2C%0A%20%20date%20TIMESTAMPTZ%20NOT%20NULL%2C%0A%20%20location%20VARCHAR(255)%20NOT%20NULL%2C%0A%20%20total_seats%20INTEGER%20NOT%20NULL%2C%0A%20%20available_seats%20INTEGER%20NOT%20NULL%2C%0A%20%20price%20NUMERIC(12%2C2)%20NOT%20NULL%2C%0A%20%20organizer_id%20BIGINT%20NOT%20NULL%2C%0A%20%20created_at%20TIMESTAMPTZ%20NOT%20NULL%20DEFAULT%20CURRENT_TIMESTAMP%2C%0A%20%20updated_at%20TIMESTAMPTZ%20NOT%20NULL%20DEFAULT%20CURRENT_TIMESTAMP%2C%0A%20%20CONSTRAINT%20events_total_seats_check%20CHECK%20(total_seats%20%3E%200)%2C%0A%20%20CONSTRAINT%20events_available_seats_check%20CHECK%20(available_seats%20%3E%3D%200%20AND%20available_seats%20%3C%3D%20total_seats)%2C%0A%20%20CONSTRAINT%20events_price_check%20CHECK%20(price%20%3E%3D%200)%2C%0A%20%20CONSTRAINT%20events_organized_by_user_fk%20FOREIGN%20KEY%20(organizer_id)%20REFERENCES%20users(id)%0A)%3B%0ACREATE%20TABLE%20bookings%20(%0A%20%20id%20BIGINT%20GENERATED%20BY%20DEFAULT%20AS%20IDENTITY%20PRIMARY%20KEY%2C%0A%20%20event_id%20BIGINT%20NOT%20NULL%2C%0A%20%20attendee_id%20BIGINT%20NOT%20NULL%2C%0A%20%20tickets_booked%20INTEGER%20NOT%20NULL%2C%0A%20%20total_price%20NUMERIC(12%2C2)%20NOT%20NULL%2C%0A%20%20status%20VARCHAR(20)%20NOT%20NULL%20DEFAULT%20'confirmed'%2C%0A%20%20created_at%20TIMESTAMPTZ%20NOT%20NULL%20DEFAULT%20CURRENT_TIMESTAMP%2C%0A%20%20updated_at%20TIMESTAMPTZ%20NOT%20NULL%20DEFAULT%20CURRENT_TIMESTAMP%2C%0A%20%20CONSTRAINT%20bookings_tickets_booked_check%20CHECK%20(tickets_booked%20%3E%200)%2C%0A%20%20CONSTRAINT%20bookings_total_price_check%20CHECK%20(total_price%20%3E%3D%200)%2C%0A%20%20CONSTRAINT%20bookings_status_check%20CHECK%20(status%20IN%20('confirmed'%2C%20'cancelled'))%2C%0A%20%20CONSTRAINT%20bookings_made_by_user_fk%20FOREIGN%20KEY%20(attendee_id)%20REFERENCES%20users(id)%2C%0A%20%20CONSTRAINT%20bookings_for_event_fk%20FOREIGN%20KEY%20(event_id)%20REFERENCES%20events(id)%0A)%3B%0ACOMMENT%20ON%20COLUMN%20users.role%20IS%20'Both%20roles%20may%20book%3B%20an%20organizer%20cannot%20book%20their%20own%20event.'%3B%0ACOMMENT%20ON%20COLUMN%20events.available_seats%20IS%20'A%20new%20event%20starts%20with%20all%20seats%20available.%20Range%3A%20zero%20to%20total_seats.'%3B%0ACOMMENT%20ON%20COLUMN%20events.organizer_id%20IS%20'The%20referenced%20user%20must%20have%20role%20organizer.'%3B%0ACOMMENT%20ON%20COLUMN%20bookings.total_price%20IS%20'Price%20snapshot%20calculated%20at%20booking%20time%3B%20later%20event%20price%20changes%20do%20not%20change%20it.'%3B%0ACOMMENT%20ON%20COLUMN%20bookings.status%20IS%20'Cancellation%20restores%20seats%20but%20preserves%20the%20booking%20history.'%3B%0ACOMMENT%20ON%20COLUMN%20users.updated_at%20IS%20'Refreshed%20automatically%20on%20every%20row%20update.'%3B%0ACOMMENT%20ON%20COLUMN%20events.updated_at%20IS%20'Refreshed%20automatically%20on%20every%20row%20update.'%3B%0ACOMMENT%20ON%20COLUMN%20bookings.updated_at%20IS%20'Refreshed%20automatically%20on%20every%20row%20update.'%3B)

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
