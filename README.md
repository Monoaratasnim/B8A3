# EventHive Event Booking System

## Project Overview
EventHive is a PostgreSQL database project for an event booking platform.  
It stores users, events and bookings, and answers practical questions such as which events have never been booked, which tech events still have free seats, and how much each popular event has earned.

The project shows relational design (primary keys, foreign keys, constraints) together with the four core SQL query types: joins, existence checks, filtering and grouping.

---

## Design Considerations
- The database has three tables: users, events and bookings.
- One user can book the same event more than once, and one event can be booked by many users.
- Roles and booking statuses use CHECK constraints, so only the allowed values can be stored.
- A booking keeps its total price as it was at the time of booking. A later change to an event's ticket price does not change old bookings.
- A new event starts with all seats available, and the number of available seats always stays between zero and the total number of seats.
- A confirmed booking takes its seats, and a booking is rejected if there are too few seats left.
- Cancelling a booking gives its seats back and keeps the record in the booking history. Bookings are never deleted.
- An organizer can book tickets, but only for events run by someone else.
- Money is stored with two decimal places, and event dates are stored with their time zone.
- Passwords are stored as hashes, never as plain text.
- Every table has `created_at` and `updated_at` timestamps that fill in automatically, and `updated_at` refreshes whenever a row changes.
- SQL keywords are written in UPPERCASE and every table has a short alias to keep the queries readable.

---

## Database Tables

### Users Table
Stores everyone who uses the platform, both attendees and organizers.

Attributes:
- id (Primary Key, auto-generated)
- name (required)
- email (Unique, required)
- password (required, hashed)
- role (attendee or organizer, default attendee)
- created_at, updated_at

---

### Events Table
Stores the events that organizers publish.

Attributes:
- id (Primary Key, auto-generated)
- title (required, not unique because different events can share a title)
- description (required)
- category (required)
- date (required, date and time)
- location (required)
- total_seats (greater than 0)
- available_seats (between 0 and total_seats, starts equal to total_seats)
- price (0 or more, two decimal places)
- organizer_id (Foreign Key referencing Users, must be an organizer)
- created_at, updated_at

---

### Bookings Table
Stores every time a user books tickets for an event. It links users and events.

Attributes:
- id (Primary Key, auto-generated)
- event_id (Foreign Key referencing Events)
- attendee_id (Foreign Key referencing Users, cannot be the event's own organizer)
- tickets_booked (at least 1)
- total_price (tickets_booked × ticket price, fixed at booking time)
- status (confirmed or cancelled, default confirmed)
- created_at, updated_at

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User → Events (organizes) | 1:N | N:1 | An organizer can run zero or more events. Each event has one organizer. |
| User → Bookings (makes) | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings (receives) | 1:N | N:1 | An event can have zero or more bookings. Each booking is for one event. |
| Users ↔ Events (attendance) | M:N | M:N | A user can attend many events and an event can have many attendees. The bookings table sits in the middle and holds the extra data such as ticket count, total price and status. |

The organizer relationship is separate from attendance.

---

## ERD
[EventHive ERD](https://tinyurl.com/4n8zyfsf)

---

## queries.sql Explanation

All four queries are written in the queries.sql file, in order, and each one is labelled with a comment.

---

### Query 1: INNER JOIN
Requirement:  
Show every booking with the attendee's name and the event's title, including cancelled bookings, ordered by booking ID.

Explanation:  
The bookings table is joined to users through attendee_id and to events through event_id, both with INNER JOIN.  
Every booking has a valid user and a valid event because of the foreign keys, so no booking is lost.  
Confirmed and cancelled bookings both appear, and ORDER BY booking ID gives the required order.

---

### Query 2: NOT EXISTS
Requirement:  
Find events that have never received a booking.

Explanation:  
For each event, the inner SELECT looks for any row in bookings that points to it.  
NOT EXISTS keeps the event only when that search finds nothing.  
An event whose only booking was cancelled still has booking history, so it is not listed.

---

### Query 3: WHERE
Requirement:  
List tech events that still have at least one free seat and start on or after 1 February 2027 at 09:00 in Dhaka.

Explanation:  
Three conditions are joined with AND: the category is tech, available_seats is above zero, and the event date is on or after `2027-02-01 09:00:00+06` (the cutoff itself is included).  
A tech event with no free seat is filtered out, even if it starts after the cutoff.  
The result is sorted by start time, then by event ID.

---

### Query 4: GROUP BY and HAVING
Requirement:  
Find events with more than two confirmed bookings and show how many confirmed bookings each has, the tickets sold and the revenue from them.

Explanation:  
WHERE removes cancelled bookings before the grouping happens, because WHERE filters rows.  
GROUP BY event ID makes one group per event, which keeps two events with the same title separate.  
HAVING then removes groups with two or fewer confirmed bookings, because HAVING filters groups after COUNT and SUM are calculated.  
The result is sorted by revenue (highest first), then by event ID.

---

## Key Features
- Clean three-table design with proper keys and constraints
- Seat counts kept correct by triggers on every booking and cancellation
- Ticket price snapshot stored at booking time
- Booking history kept: cancelled bookings are never deleted
- Use of INNER JOIN, NOT EXISTS, WHERE, GROUP BY, HAVING, COUNT and SUM
- Queries tested in PostgreSQL against a small sample dataset (5 users, 7 events, 15 bookings)

---

## Viva Video
[EventHive Viva Video](https://drive.google.com/file/d/1FpNxjnb1Bqc786m_3kIHrxdwqepMdjYW/view?usp=sharing)

---

## Conclusion
EventHive shows how an event booking platform can be modelled with three related tables and queried with joins, existence checks, filters and grouped reports. Constraints and triggers keep seats, prices and booking history correct inside the database itself.
