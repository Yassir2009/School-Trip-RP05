# School Trip Seat Booking

## About

School Trip Seat Booking helps students reserve a seat for a school trip while respecting the bus capacity, booking deadline and parental consent rule.

## How to use it

1. Enter the number of booked seats and days remaining before the trip using `can_book(booked_seats, days_before_trip)` in `rules.py`.
2. Read the result: `booked`, `waiting_list` or `closed`.
3. Check consent using `booking_status(has_consent, hours_since_booking)` to see whether the booking is `confirmed`, `held` or `cancelled`.

Example: `can_book(44, 5)` returns `"booked"`. A booking without consent is held for less than 48 hours, then cancelled.

## How to add a change

1. Create a new branch from `main` and commit a small change with a clear message.
2. Run the tests and open a pull request using the repository template.
3. Request a review, address feedback and merge only after the required approval.

## Team

Yassir Alhazmi — individual submission (Product Owner, Software Developer, QA Tester and QA Engineer).

## Run the tests

Requires Python and pytest:

```bash
python -m pip install pytest
python -m pytest -q
```

The four added boundary cases check the final available seat, a full bus, 47 hours without consent and 48 hours without consent.
