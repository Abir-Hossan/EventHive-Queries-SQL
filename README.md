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

[Open updated EventHive ERD in DrawSQL](https://drawsql.app/draw?driver=pgsql#ddl=CREATE%20TABLE%20users%20%28%0A%20%20id%20BIGINT%20GENERATED%20BY%20DEFAULT%20AS%20IDENTITY%20PRIMARY%20KEY%2C%0A%20%20name%20VARCHAR%28100%29%20NOT%20NULL%2C%0A%20%20email%20VARCHAR%28255%29%20NOT%20NULL%20UNIQUE%2C%0A%20%20password%20TEXT%20NOT%20NULL%2C%0A%20%20role%20VARCHAR%2820%29%20NOT%20NULL%20DEFAULT%20%27attendee%27%2C%0A%20%20created_at%20TIMESTAMPTZ%20NOT%20NULL%20DEFAULT%20CURRENT_TIMESTAMP%2C%0A%20%20updated_at%20TIMESTAMPTZ%20NOT%20NULL%20DEFAULT%20CURRENT_TIMESTAMP%2C%0A%20%20CONSTRAINT%20users_role_check%20CHECK%20%28role%20IN%20%28%27attendee%27%2C%20%27organizer%27%29%29%0A%29%3B%0A%0ACREATE%20TABLE%20events%20%28%0A%20%20id%20BIGINT%20GENERATED%20BY%20DEFAULT%20AS%20IDENTITY%20PRIMARY%20KEY%2C%0A%20%20title%20VARCHAR%28200%29%20NOT%20NULL%2C%0A%20%20description%20TEXT%20NOT%20NULL%2C%0A%20%20category%20VARCHAR%28100%29%20NOT%20NULL%2C%0A%20%20date%20TIMESTAMPTZ%20NOT%20NULL%2C%0A%20%20location%20VARCHAR%28255%29%20NOT%20NULL%2C%0A%20%20total_seats%20INTEGER%20NOT%20NULL%2C%0A%20%20available_seats%20INTEGER%20NOT%20NULL%2C%0A%20%20price%20NUMERIC%2812%2C2%29%20NOT%20NULL%2C%0A%20%20organizer_id%20BIGINT%20NOT%20NULL%2C%0A%20%20created_at%20TIMESTAMPTZ%20NOT%20NULL%20DEFAULT%20CURRENT_TIMESTAMP%2C%0A%20%20updated_at%20TIMESTAMPTZ%20NOT%20NULL%20DEFAULT%20CURRENT_TIMESTAMP%2C%0A%20%20CONSTRAINT%20events_total_seats_check%20CHECK%20%28total_seats%20%3E%200%29%2C%0A%20%20CONSTRAINT%20events_available_seats_check%20CHECK%20%28available_seats%20%3E%3D%200%20AND%20available_seats%20%3C%3D%20total_seats%29%2C%0A%20%20CONSTRAINT%20events_price_check%20CHECK%20%28price%20%3E%3D%200%29%2C%0A%20%20CONSTRAINT%20fk_events_organizer_users%20FOREIGN%20KEY%20%28organizer_id%29%20REFERENCES%20users%28id%29%0A%29%3B%0A%0ACREATE%20TABLE%20bookings%20%28%0A%20%20id%20BIGINT%20GENERATED%20BY%20DEFAULT%20AS%20IDENTITY%20PRIMARY%20KEY%2C%0A%20%20event_id%20BIGINT%20NOT%20NULL%2C%0A%20%20attendee_id%20BIGINT%20NOT%20NULL%2C%0A%20%20tickets_booked%20INTEGER%20NOT%20NULL%2C%0A%20%20total_price%20NUMERIC%2812%2C2%29%20NOT%20NULL%2C%0A%20%20status%20VARCHAR%2820%29%20NOT%20NULL%20DEFAULT%20%27confirmed%27%2C%0A%20%20created_at%20TIMESTAMPTZ%20NOT%20NULL%20DEFAULT%20CURRENT_TIMESTAMP%2C%0A%20%20updated_at%20TIMESTAMPTZ%20NOT%20NULL%20DEFAULT%20CURRENT_TIMESTAMP%2C%0A%20%20CONSTRAINT%20bookings_tickets_booked_check%20CHECK%20%28tickets_booked%20%3E%200%29%2C%0A%20%20CONSTRAINT%20bookings_total_price_check%20CHECK%20%28total_price%20%3E%3D%200%29%2C%0A%20%20CONSTRAINT%20bookings_status_check%20CHECK%20%28status%20IN%20%28%27confirmed%27%2C%20%27cancelled%27%29%29%2C%0A%20%20CONSTRAINT%20fk_bookings_attendee_users%20FOREIGN%20KEY%20%28attendee_id%29%20REFERENCES%20users%28id%29%2C%0A%20%20CONSTRAINT%20fk_bookings_event_events%20FOREIGN%20KEY%20%28event_id%29%20REFERENCES%20events%28id%29%0A%29%3B%0A%0ACOMMENT%20ON%20TABLE%20users%20IS%20%27User%20accounts%20for%20attendees%20and%20organizers.%20One%20user%20can%20organize%20many%20events%20and%20make%20many%20bookings.%27%3B%0ACOMMENT%20ON%20TABLE%20events%20IS%20%27Each%20event%20belongs%20to%20exactly%20one%20organizer.%20One%20event%20can%20receive%20many%20bookings.%20Event%20titles%20are%20not%20unique.%27%3B%0ACOMMENT%20ON%20TABLE%20bookings%20IS%20%27Booking%20junction%20table%20between%20users%20and%20events.%20It%20resolves%20the%20attendance%20many-to-many%20relationship%20and%20stores%20ticket%20count%2C%20booking-time%20total%2C%20and%20status.%27%3B%0A%0ACOMMENT%20ON%20COLUMN%20users.email%20IS%20%27UNIQUE%20and%20NOT%20NULL.%27%3B%0ACOMMENT%20ON%20COLUMN%20users.password%20IS%20%27Store%20a%20password%20hash%2C%20never%20plain-text%20password.%27%3B%0ACOMMENT%20ON%20COLUMN%20users.role%20IS%20%27DEFAULT%20attendee.%20Allowed%20values%3A%20attendee%20or%20organizer.%20Both%20roles%20may%20book%2C%20but%20an%20organizer%20cannot%20book%20their%20own%20event.%27%3B%0ACOMMENT%20ON%20COLUMN%20users.created_at%20IS%20%27Automatically%20populated%20with%20the%20row%20creation%20timestamp.%27%3B%0ACOMMENT%20ON%20COLUMN%20users.updated_at%20IS%20%27DEFAULT%20CURRENT_TIMESTAMP%3B%20refresh%20this%20value%20automatically%20whenever%20the%20row%20is%20updated.%27%3B%0A%0ACOMMENT%20ON%20COLUMN%20events.title%20IS%20%27Required%2C%20but%20deliberately%20not%20unique.%20Different%20events%20may%20share%20the%20same%20title.%27%3B%0ACOMMENT%20ON%20COLUMN%20events.total_seats%20IS%20%27CHECK%3A%20must%20be%20greater%20than%20zero.%27%3B%0ACOMMENT%20ON%20COLUMN%20events.available_seats%20IS%20%27CHECK%3A%20between%20zero%20and%20total_seats.%20A%20new%20event%20starts%20with%20available_seats%20equal%20to%20total_seats.%27%3B%0ACOMMENT%20ON%20COLUMN%20events.price%20IS%20%27NUMERIC%2812%2C2%29%3B%20must%20be%20zero%20or%20greater.%27%3B%0ACOMMENT%20ON%20COLUMN%20events.organizer_id%20IS%20%27FK%20to%20users.id.%20One%20organizer%20can%20organize%20zero%20or%20many%20events%3B%20each%20event%20has%20exactly%20one%20organizer.%20The%20referenced%20user%20must%20have%20role%20organizer.%27%3B%0ACOMMENT%20ON%20COLUMN%20events.created_at%20IS%20%27Automatically%20populated%20with%20the%20row%20creation%20timestamp.%27%3B%0ACOMMENT%20ON%20COLUMN%20events.updated_at%20IS%20%27DEFAULT%20CURRENT_TIMESTAMP%3B%20refresh%20this%20value%20automatically%20whenever%20the%20row%20is%20updated.%27%3B%0A%0ACOMMENT%20ON%20COLUMN%20bookings.event_id%20IS%20%27FK%20to%20events.id.%20One%20event%20can%20have%20zero%20or%20many%20bookings%3B%20each%20booking%20belongs%20to%20exactly%20one%20event.%27%3B%0ACOMMENT%20ON%20COLUMN%20bookings.attendee_id%20IS%20%27FK%20to%20users.id.%20One%20user%20can%20make%20zero%20or%20many%20bookings%3B%20each%20booking%20belongs%20to%20exactly%20one%20user.%27%3B%0ACOMMENT%20ON%20COLUMN%20bookings.tickets_booked%20IS%20%27CHECK%3A%20must%20be%20greater%20than%20zero.%27%3B%0ACOMMENT%20ON%20COLUMN%20bookings.total_price%20IS%20%27Must%20be%20zero%20or%20greater.%20Snapshot%20of%20ticket%20price%20at%20booking%20time%3B%20later%20event%20price%20changes%20must%20not%20alter%20this%20total.%27%3B%0ACOMMENT%20ON%20COLUMN%20bookings.status%20IS%20%27DEFAULT%20confirmed.%20Allowed%20values%3A%20confirmed%20or%20cancelled.%20Cancellation%20restores%20seats%20but%20keeps%20the%20booking%20history.%27%3B%0ACOMMENT%20ON%20COLUMN%20bookings.created_at%20IS%20%27Automatically%20populated%20with%20the%20row%20creation%20timestamp.%27%3B%0ACOMMENT%20ON%20COLUMN%20bookings.updated_at%20IS%20%27DEFAULT%20CURRENT_TIMESTAMP%3B%20refresh%20this%20value%20automatically%20whenever%20the%20row%20is%20updated.%27%3B)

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
