# EventHive · Database Design and SQL Reporting

> A PostgreSQL database for an event booking system, with an entity relationship diagram and four reporting queries.

Repository contents:

```text
.
├── README.md     This document
└── queries.sql   Four PostgreSQL reporting queries
```

---

## 1. Project Overview

EventHive is an event booking system. Organizers create events, and attendees book tickets for them. This project designs the PostgreSQL database behind such a system and writes four reports for organizers.

The reports answer two questions:

- Which events have never received a booking?
- How much has each event earned from confirmed bookings?

The design must handle two rules. A single booking can cover several tickets, and a cancellation releases the reserved seats but keeps the booking in the history. The reports therefore exclude cancelled bookings from sales and revenue.

---

## 2. Design Considerations

| Decision | Reason |
|---|---|
| **Three tables, one kind of record each** | `users`, `events` and `bookings` keep their data separate. Bookings are a separate table so that one event can have many bookings and each booking can be cancelled without losing its history. |
| **Price snapshot in `bookings.total_price`** | The total is calculated from the ticket price at the time of booking. Later price changes do not alter earlier totals, so revenue stays accurate. |
| **Cancellation as a status, not a deletion** | Changing `status` to `cancelled` keeps the full booking history. Sales and revenue reports filter on `status = 'confirmed'`. |
| **`CHECK` constraints for allowed values** | `users.role` accepts only `attendee` or `organizer`. `bookings.status` accepts only `confirmed` or `cancelled`. |
| **Numeric validation** | Capacity must be greater than zero. Available seats must stay between zero and capacity. Prices and totals cannot be negative. A booking must reserve at least one ticket. |
| **`NUMERIC(10,2)` for money** | Exact decimal arithmetic avoids the rounding errors that floating-point types can cause. |
| **`TIMESTAMPTZ` for dates** | The event start time is stored unambiguously, which matters for the Dhaka time cutoff in Query 3. |
| **Unique email** | Each account has one email address, enforced by a `UNIQUE` constraint. |
| **Hashed passwords** | The `password` column is designed to store a hash, never the plain text. |

**Rules outside the SQL schema.** Some rules need triggers or application code: an organizer cannot book their own event, a booking reduces `available_seats` and is rejected when seats are short, a cancellation restores seats, and `updated_at` changes on every update. These are described in the ERD notes and are not part of the table definitions.

---

## 3. Database Tables

### `users`

Accounts for attendees and organizers.

| Column | Type | Constraints |
|---|---|---|
| `id` | `BIGINT` identity | Primary key |
| `name` | `VARCHAR(100)` | Required |
| `email` | `VARCHAR(255)` | Required, unique |
| `password` | `VARCHAR(255)` | Required, stores a hash |
| `role` | `VARCHAR(20)` | Required, default `attendee`, allowed: `attendee`, `organizer` |
| `created_at` | `TIMESTAMPTZ` | Required, default `NOW()` |
| `updated_at` | `TIMESTAMPTZ` | Required, default `NOW()` |

### `events`

Events and the organizer who runs each one.

| Column | Type | Constraints |
|---|---|---|
| `id` | `BIGINT` identity | Primary key |
| `title` | `VARCHAR(200)` | Required; different events may share a title |
| `description` | `TEXT` | Required |
| `category` | `VARCHAR(50)` | Required, for example `tech` |
| `date` | `TIMESTAMPTZ` | Required, start date and time |
| `location` | `VARCHAR(200)` | Required |
| `total_seats` | `INTEGER` | Required, greater than 0 |
| `available_seats` | `INTEGER` | Required, between 0 and `total_seats` |
| `price` | `NUMERIC(10,2)` | Required, default `0.00`, not negative |
| `organizer_id` | `BIGINT` | Required, foreign key to `users.id` |
| `created_at` | `TIMESTAMPTZ` | Required, default `NOW()` |
| `updated_at` | `TIMESTAMPTZ` | Required, default `NOW()` |

### `bookings`

One booking links one attendee to one event.

| Column | Type | Constraints |
|---|---|---|
| `id` | `BIGINT` identity | Primary key |
| `event_id` | `BIGINT` | Required, foreign key to `events.id` |
| `attendee_id` | `BIGINT` | Required, foreign key to `users.id` |
| `tickets_booked` | `INTEGER` | Required, greater than 0 |
| `total_price` | `NUMERIC(10,2)` | Required, not negative, fixed at booking time |
| `status` | `VARCHAR(20)` | Required, default `confirmed`, allowed: `confirmed`, `cancelled` |
| `created_at` | `TIMESTAMPTZ` | Required, default `NOW()` |
| `updated_at` | `TIMESTAMPTZ` | Required, default `NOW()` |

---

## 4. Table Relationships

| Relationship | Cardinality | Meaning |
|---|---|---|
| User organizes Events | **1:N** (N:1 from the event side) | One organizer can run many events. Each event has exactly one organizer. |
| User makes Bookings | **1:N** (N:1 from the booking side) | One user can make many bookings. Each booking belongs to one user. |
| Event receives Bookings | **1:N** (N:1 from the booking side) | One event can have many bookings. Each booking is for one event. |
| Users attend Events | **M:N** | A user can attend many events and an event can have many attendees. This is modelled through `bookings`. |

The organizer relationship (`users` to `events`) is separate from attendance. An organizer is linked to the events they run through `events.organizer_id`. Attendance is recorded only in `bookings`.

---

## 5. ERD

**Diagram:** https://drawsql.app/teams/mortuja/diagrams/eventhive

The layout was arranged with `users` at the top and `events` and `bookings` below, so connectors do not cross. Each relationship is labelled at both ends (`1` and `N`), and the diagram is shared with view access. The diagram shows field names, data types, keys and constraints. Rules that a diagram cannot show are written in a note on the canvas.

---

## 6. Queries Explanation

All four queries are in [`queries.sql`](queries.sql), in order, each labelled with a comment.

**Query 1 · Booking history.** Lists every booking, including cancelled ones. It joins `bookings` to `users` for the attendee name and to `events` for the event title, using `INNER JOIN`. Every booking has a valid attendee and event, so each booking appears once. Ordered by booking ID.

**Query 2 · Events with no booking history.** Returns events that have no row in `bookings`. It uses `NOT EXISTS` with a subquery that looks for any booking pointing to the event. A cancelled booking still counts as history, so an event with only cancelled bookings is excluded. Ordered by event ID.

**Query 3 · Available tech events.** Combines three conditions with `AND`: the category is `tech`, at least one seat is available, and the start time is on or after `2027-02-01 09:00:00+06`. The cutoff is fixed, so results do not change with the current date. Ordered by start time, then event ID.

**Query 4 · Ticket sales and revenue.** Reports events with more than two confirmed bookings. `WHERE` keeps only confirmed bookings before grouping. `GROUP BY` uses the event ID and title, so events that share a title stay separate. `HAVING` then keeps only events with more than two bookings. `COUNT` and `SUM` calculate the bookings, tickets and revenue. Ordered by revenue (highest first), then event ID.

---

## 7. Key Features

- Relational design with primary keys, foreign keys and `UNIQUE`, `CHECK`, `NOT NULL` and `DEFAULT` constraints
- Many-to-many attendance through a junction table (`bookings`)
- Price snapshot in each booking, so revenue reports remain correct after price changes
- Cancellation as a status, so booking history is kept
- SQL concepts used: `INNER JOIN`, `NOT EXISTS`, `WHERE` with `AND`, `GROUP BY`, `HAVING`, `COUNT`, `SUM`, multi-column `ORDER BY`, and a timezone-aware date cutoff

---

## 8. Viva Video

**Recording:** https://drive.google.com/drive/folders/1iDK6AhHdNCugB_3LbbJwBQ4jQ1Ai0zbm

---

## 9. Conclusion

This project models a small event booking system in PostgreSQL. The three tables and their constraints keep the data valid. The four queries answer the organizers' questions about bookings, unbooked events, available tech events and revenue. Cancelled bookings are kept for history but excluded from sales, and each booking records its price at the time of purchase. These choices keep the reports accurate as the data changes.