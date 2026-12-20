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

[Open improved EventHive ERD in DrawSQL](https://drawsql.app/draw?driver=pgsql#patch=%7B%22strategy%22%3A%22merge%22%2C%22tables%22%3A%5B%7B%22name%22%3A%22users%22%2C%22left%22%3A80%2C%22top%22%3A160%2C%22comment%22%3A%22Accounts%20for%20attendees%20and%20organizers.%22%2C%22columns%22%3A%5B%7B%22name%22%3A%22id%22%2C%22type%22%3A%22bigint%22%2C%22is_primary_key%22%3Atrue%2C%22is_auto_increment%22%3Atrue%2C%22is_nullable%22%3Afalse%2C%22comment%22%3A%22Primary%20key.%20Generated%20automatically.%22%7D%2C%7B%22name%22%3A%22name%22%2C%22type%22%3A%22varchar%22%2C%22length%22%3A100%2C%22is_nullable%22%3Afalse%7D%2C%7B%22name%22%3A%22email%22%2C%22type%22%3A%22varchar%22%2C%22length%22%3A255%2C%22is_nullable%22%3Afalse%2C%22is_unique_key%22%3Atrue%2C%22comment%22%3A%22Unique%20email%20address.%22%7D%2C%7B%22name%22%3A%22password%22%2C%22type%22%3A%22text%22%2C%22is_nullable%22%3Afalse%2C%22comment%22%3A%22Store%20a%20password%20hash%2C%20never%20plain%20text.%22%7D%2C%7B%22name%22%3A%22role%22%2C%22type%22%3A%22varchar%22%2C%22length%22%3A20%2C%22is_nullable%22%3Afalse%2C%22default%22%3A%22%27attendee%27%22%2C%22comment%22%3A%22Allowed%20values%3A%20attendee%2C%20organizer.%20Both%20may%20book%3B%20organizer%20cannot%20book%20own%20event.%22%7D%2C%7B%22name%22%3A%22created_at%22%2C%22type%22%3A%22timestamptz%22%2C%22is_nullable%22%3Afalse%2C%22default%22%3A%22CURRENT_TIMESTAMP%22%7D%2C%7B%22name%22%3A%22updated_at%22%2C%22type%22%3A%22timestamptz%22%2C%22is_nullable%22%3Afalse%2C%22default%22%3A%22CURRENT_TIMESTAMP%22%2C%22comment%22%3A%22Must%20be%20refreshed%20automatically%20whenever%20the%20row%20is%20updated.%22%7D%5D%7D%2C%7B%22name%22%3A%22events%22%2C%22left%22%3A630%2C%22top%22%3A160%2C%22comment%22%3A%22Events%20organized%20by%20users.%20Titles%20are%20not%20unique.%22%2C%22columns%22%3A%5B%7B%22name%22%3A%22id%22%2C%22type%22%3A%22bigint%22%2C%22is_primary_key%22%3Atrue%2C%22is_auto_increment%22%3Atrue%2C%22is_nullable%22%3Afalse%2C%22comment%22%3A%22Primary%20key.%20Generated%20automatically.%22%7D%2C%7B%22name%22%3A%22title%22%2C%22type%22%3A%22varchar%22%2C%22length%22%3A200%2C%22is_nullable%22%3Afalse%2C%22comment%22%3A%22Not%20unique%3B%20different%20events%20may%20share%20a%20title.%22%7D%2C%7B%22name%22%3A%22description%22%2C%22type%22%3A%22text%22%2C%22is_nullable%22%3Afalse%7D%2C%7B%22name%22%3A%22category%22%2C%22type%22%3A%22varchar%22%2C%22length%22%3A100%2C%22is_nullable%22%3Afalse%7D%2C%7B%22name%22%3A%22date%22%2C%22type%22%3A%22timestamptz%22%2C%22is_nullable%22%3Afalse%7D%2C%7B%22name%22%3A%22location%22%2C%22type%22%3A%22varchar%22%2C%22length%22%3A255%2C%22is_nullable%22%3Afalse%7D%2C%7B%22name%22%3A%22total_seats%22%2C%22type%22%3A%22integer%22%2C%22is_nullable%22%3Afalse%2C%22comment%22%3A%22CHECK%20total_seats%20%3E%200.%22%7D%2C%7B%22name%22%3A%22available_seats%22%2C%22type%22%3A%22integer%22%2C%22is_nullable%22%3Afalse%2C%22comment%22%3A%22CHECK%200%20%3C%3D%20available_seats%20%3C%3D%20total_seats.%20Initially%20equals%20total_seats.%22%7D%2C%7B%22name%22%3A%22price%22%2C%22type%22%3A%22numeric%22%2C%22driver_data_type_params%22%3A%5B12%2C2%5D%2C%22is_nullable%22%3Afalse%2C%22comment%22%3A%22CHECK%20price%20%3E%3D%200.%22%7D%2C%7B%22name%22%3A%22organizer_id%22%2C%22type%22%3A%22bigint%22%2C%22is_nullable%22%3Afalse%2C%22is_index%22%3Atrue%2C%22comment%22%3A%22FK%20to%20users.id.%20One%20organizer%20can%20organize%20many%20events%3B%20each%20event%20has%20one%20organizer.%22%7D%2C%7B%22name%22%3A%22created_at%22%2C%22type%22%3A%22timestamptz%22%2C%22is_nullable%22%3Afalse%2C%22default%22%3A%22CURRENT_TIMESTAMP%22%7D%2C%7B%22name%22%3A%22updated_at%22%2C%22type%22%3A%22timestamptz%22%2C%22is_nullable%22%3Afalse%2C%22default%22%3A%22CURRENT_TIMESTAMP%22%2C%22comment%22%3A%22Must%20be%20refreshed%20automatically%20whenever%20the%20row%20is%20updated.%22%7D%5D%7D%2C%7B%22name%22%3A%22bookings%22%2C%22left%22%3A365%2C%22top%22%3A660%2C%22comment%22%3A%22Junction%20table%20for%20user%20attendance%20at%20events.%20Preserves%20booking%20history.%22%2C%22columns%22%3A%5B%7B%22name%22%3A%22id%22%2C%22type%22%3A%22bigint%22%2C%22is_primary_key%22%3Atrue%2C%22is_auto_increment%22%3Atrue%2C%22is_nullable%22%3Afalse%2C%22comment%22%3A%22Primary%20key.%20Generated%20automatically.%22%7D%2C%7B%22name%22%3A%22event_id%22%2C%22type%22%3A%22bigint%22%2C%22is_nullable%22%3Afalse%2C%22is_index%22%3Atrue%2C%22comment%22%3A%22FK%20to%20events.id.%20Each%20booking%20belongs%20to%20one%20event.%22%7D%2C%7B%22name%22%3A%22attendee_id%22%2C%22type%22%3A%22bigint%22%2C%22is_nullable%22%3Afalse%2C%22is_index%22%3Atrue%2C%22comment%22%3A%22FK%20to%20users.id.%20Each%20booking%20belongs%20to%20one%20user.%22%7D%2C%7B%22name%22%3A%22tickets_booked%22%2C%22type%22%3A%22integer%22%2C%22is_nullable%22%3Afalse%2C%22comment%22%3A%22CHECK%20tickets_booked%20%3E%200.%22%7D%2C%7B%22name%22%3A%22total_price%22%2C%22type%22%3A%22numeric%22%2C%22driver_data_type_params%22%3A%5B12%2C2%5D%2C%22is_nullable%22%3Afalse%2C%22comment%22%3A%22CHECK%20total_price%20%3E%3D%200.%20Snapshot%20at%20booking%20time.%22%7D%2C%7B%22name%22%3A%22status%22%2C%22type%22%3A%22varchar%22%2C%22length%22%3A20%2C%22is_nullable%22%3Afalse%2C%22default%22%3A%22%27confirmed%27%22%2C%22comment%22%3A%22Allowed%20values%3A%20confirmed%2C%20cancelled.%20Default%20confirmed.%22%7D%2C%7B%22name%22%3A%22created_at%22%2C%22type%22%3A%22timestamptz%22%2C%22is_nullable%22%3Afalse%2C%22default%22%3A%22CURRENT_TIMESTAMP%22%7D%2C%7B%22name%22%3A%22updated_at%22%2C%22type%22%3A%22timestamptz%22%2C%22is_nullable%22%3Afalse%2C%22default%22%3A%22CURRENT_TIMESTAMP%22%2C%22comment%22%3A%22Must%20be%20refreshed%20automatically%20whenever%20the%20row%20is%20updated.%22%7D%5D%7D%5D%2C%22relationships%22%3A%5B%7B%22type%22%3A%22one-to-many%22%2C%22source_table%22%3A%22users%22%2C%22source_column%22%3A%22id%22%2C%22target_table%22%3A%22events%22%2C%22target_column%22%3A%22organizer_id%22%7D%2C%7B%22type%22%3A%22one-to-many%22%2C%22source_table%22%3A%22users%22%2C%22source_column%22%3A%22id%22%2C%22target_table%22%3A%22bookings%22%2C%22target_column%22%3A%22attendee_id%22%7D%2C%7B%22type%22%3A%22one-to-many%22%2C%22source_table%22%3A%22events%22%2C%22source_column%22%3A%22id%22%2C%22target_table%22%3A%22bookings%22%2C%22target_column%22%3A%22event_id%22%7D%5D%2C%22sticky_notes%22%3A%5B%7B%22content%22%3A%22RELATIONSHIPS%5CnUsers%201%3AN%20Events%20%E2%80%94%20one%20organizer%20can%20organize%20many%20events%3B%20each%20event%20belongs%20to%20one%20organizer.%5CnUsers%201%3AN%20Bookings%20%E2%80%94%20one%20user%20can%20make%20many%20bookings%3B%20each%20booking%20belongs%20to%20one%20user.%5CnEvents%201%3AN%20Bookings%20%E2%80%94%20one%20event%20can%20receive%20many%20bookings%3B%20each%20booking%20is%20for%20one%20event.%5CnAttendance%20is%20M%3AN%20between%20Users%20and%20Events%2C%20resolved%20by%20Bookings.%22%7D%2C%7B%22content%22%3A%22BUSINESS%20RULES%20%26%20CHECKS%5CnRole%3A%20attendee%20or%20organizer%3B%20default%20attendee.%20An%20organizer%20cannot%20book%20their%20own%20event.%5CnSeats%3A%20total_seats%20%3E%200%3B%20available_seats%20must%20be%20between%200%20and%20total_seats%3B%20new%20events%20start%20with%20all%20seats%20available.%5CnPrice%3A%20event%20price%20and%20booking%20total_price%20must%20be%20%3E%3D%200%3B%20use%20NUMERIC%2812%2C2%29.%5CnTickets%3A%20tickets_booked%20%3E%200.%20Status%3A%20confirmed%20or%20cancelled%3B%20default%20confirmed.%5CnConfirmed%20bookings%20reduce%20seats.%20Cancellation%20restores%20seats%20but%20keeps%20the%20booking%20record.%5CnCancelled%20bookings%20do%20not%20count%20toward%20sales%20or%20revenue.%5CnBooking%20total_price%20preserves%20the%20price%20at%20booking%20time.%20A%20user%20may%20book%20the%20same%20event%20more%20than%20once.%5CnAll%20fields%20are%20required.%20created_at%20and%20updated_at%20default%20to%20CURRENT_TIMESTAMP%3B%20updated_at%20must%20refresh%20on%20row%20update.%22%7D%5D%7D)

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
