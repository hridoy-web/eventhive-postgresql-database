# EventHive — Event Ticketing & Booking Database System 🔥

## Project Overview
EventHive is a PostgreSQL relational database project designed for an event ticketing and booking management system.
It stores users (organizers and attendees), events, and ticket bookings, and answers practical business reporting questions such as full booking history, events that have never been booked, upcoming available tech events, and confirmed ticket sales and revenue.

The project demonstrates relational schema design (primary keys, foreign keys, constraints, and cardinality) alongside four core SQL query patterns: multi-table joins, existence checks, multi-condition filtering, and grouped aggregations.

---

## Design Considerations
- The database consists of three normalized tables: `users`, `events`, and `bookings`.
- User roles (`attendee`, `organizer`) and booking statuses (`confirmed`, `cancelled`) use `CHECK` constraints instead of `ENUM` types so allowed values remain easy to extend later.
- Both attendees and organizers can book tickets, while an organizer cannot book tickets for events they organize themselves.
- A user can book the same event more than once, and different events can share the same title.
- Capacity (`total_seats`) must be positive, and `available_seats` always stays between `0` and `total_seats` inclusive (starting with all seats available).
- Ticket prices and booking totals use `NUMERIC(10, 2)` for exact two-decimal monetary precision and cannot be negative (`price >= 0`).
- Each booking stores `total_price` as a snapshot calculated at booking time (`tickets_booked * event.price`), so later changes to an event's ticket price do not alter historical booking totals.
- Confirmed bookings reduce `available_seats` (rejecting requests if insufficient seats remain), whereas cancelled bookings restore seats while keeping the record in booking history and excluding it from sales and revenue.
- Passwords are stored as hashes, never as plain text.
- Every table has an auto-generated primary key named `id` and auto-populated `created_at` and `updated_at` timestamps (`TIMESTAMPTZ`), with `updated_at` refreshed automatically on every row update.
- SQL keywords are written in UPPERCASE and every table uses a short, clear alias to keep queries readable and maintainable.

---

## Database Tables

### Users Table
Stores account details for people who organize or attend events.

Attributes:
- `id` (Primary Key, auto-generated identity)
- `name` (required)
- `email` (Unique, required)
- `password` (required, hashed)
- `role` (`attendee` or `organizer`, default `attendee`)
- `created_at`, `updated_at` (auto-populated timestamps)

---

### Events Table
Stores events created and managed by organizers.

Attributes:
- `id` (Primary Key, auto-generated identity)
- `title` (required, not unique because separate events can share a title)
- `description` (required)
- `category` (required)
- `date` (required, timestamp with time zone)
- `location` (required)
- `total_seats` (required, greater than `0`)
- `available_seats` (required, between `0` and `total_seats` inclusive)
- `price` (required, `0` or more, two decimal places)
- `organizer_id` (Foreign Key referencing `users.id`, required)
- `created_at`, `updated_at` (auto-populated timestamps)

---

### Bookings Table
Stores every ticket reservation made by a user for an event, acting as the bridge between `users` and `events`.

Attributes:
- `id` (Primary Key, auto-generated identity)
- `event_id` (Foreign Key referencing `events.id`, required)
- `attendee_id` (Foreign Key referencing `users.id`, required)
- `tickets_booked` (required, at least `1`)
- `total_price` (required, `0` or more, fixed snapshot at booking time)
- `status` (`confirmed` or `cancelled`, default `confirmed`)
- `created_at`, `updated_at` (auto-populated timestamps)

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User → Events (Organizes) | 1:N | N:1 | An organizer can run zero or more events. Each event has exactly one organizer. |
| User → Bookings (Books) | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings (Receives) | 1:N | N:1 | An event can receive zero or more bookings. Each booking is for one event. |
| Users ↔ Events (Attendance) | M:N | M:N | A user can attend many events and an event can have many attendees. The `bookings` table sits in the middle to resolve this M:N relationship while storing `tickets_booked`, `total_price`, and `status`. The organizer relationship (`users` → `events`) is separate. |

---

## ERD
[EventHive Database ERD](https://drawsql.app/teams/hridoychy/diagrams/eventhive-database-erd)

---

## queries.sql Explanation

All four PostgreSQL queries are written in `queries.sql` in exact order, each labelled with a comment (`-- Query 1` through `-- Query 4`) and producing column names that match the required output specification.

---

### Query 1: Booking History (`INNER JOIN`)
Requirement:
Return the booking ID, attendee's name, event ID, event title, ticket quantity, original booking total, and status for every booking, including cancelled bookings, ordered by booking ID ascending.

Explanation:
The `bookings` table is joined to `users` through `b.attendee_id = u.id` (ensuring the attendee's name is retrieved rather than the organizer's) and to `events` through `b.event_id = e.id`, using `INNER JOIN` across all three tables. Because foreign keys guarantee every booking references a valid user and event, all 15 bookings (both `confirmed` and `cancelled`) are returned and sorted with `ORDER BY b.id ASC`.

---

### Query 2: Events with No Booking History (`NOT EXISTS`)
Requirement:
Find events that have never received any booking, ordered by event ID ascending. Events with only cancelled bookings still count as having booking history.

Explanation:
For each event row, the correlated subquery checks whether any row in `bookings` references `e.id` without filtering on `status`. `NOT EXISTS` keeps only events where zero matching booking rows exist, ensuring events with only cancelled bookings (such as event 106) are excluded. Results are sorted with `ORDER BY e.id ASC`.

---

### Query 3: Available Tech Events (`WHERE`, `AND`, `ORDER BY`)
Requirement:
Find `tech` events that have at least one available seat and start on or after `2027-02-01 09:00:00+06` (Dhaka time), sorted by start time ascending and then event ID ascending.

Explanation:
Three conditions are combined using `WHERE` and `AND`: `e.category = 'tech'`, `e.available_seats >= 1`, and a fixed timezone-aware cutoff `e.date >= '2027-02-01 09:00:00+06'`. Using `>=` includes events starting exactly at the cutoff while excluding sold-out or earlier events. Results are ordered with `ORDER BY e.date ASC, e.id ASC`.

---

### Query 4: Ticket Sales and Revenue (`WHERE`, `GROUP BY`, `HAVING`, `COUNT`, `SUM`)
Requirement:
Report only events with more than two confirmed bookings, showing event ID, title, confirmed booking count, total tickets sold, and total confirmed revenue, sorted by highest revenue first and smaller event ID first on ties.

Explanation:
`WHERE b.status = 'confirmed'` filters out cancelled rows before grouping begins. `GROUP BY e.id, e.title` creates one group per event so separate events sharing the same title (such as the two "SQL Bootcamp" events) are never merged. `HAVING COUNT(b.id) > 2` retains only events with strictly more than two confirmed bookings after `COUNT` and `SUM` are computed. Finally, `ORDER BY revenue DESC, e.id ASC` ranks top earners first and breaks ties by the smaller event ID.

---

## Key Features
- Clean, 3NF three-table PostgreSQL schema with primary keys, foreign keys, and `CHECK` constraints
- Historical `total_price` snapshot preserved at booking time regardless of later event price updates
- Strict separation between organizer ownership and M:N event attendance via `bookings`
- Verified SQL queries covering `INNER JOIN`, `NOT EXISTS`, multi-condition `WHERE`, and `GROUP BY`/`HAVING` aggregations against the sample dataset (5 users, 7 events, 15 bookings)

---

## Conclusion
EventHive demonstrates how a real-world event booking workflow can be modelled cleanly in PostgreSQL using three relational tables, strict business rules, and accurate analytical reporting queries.
