# Slot Booking Service

30-minute bookable slots, Spring Boot + PostgreSQL + React. The whole app — UI and
API — is served from **http://localhost:8080**.

## Status

Complete and running: slot listing, the hold -> pay -> confirm lifecycle, the 5-minute
hold TTL, cancellation, and the sanity checks. Payment is mocked behind an interface.
30 tests pass, including a 20-thread race for a single slot.

## Prerequisites

- JDK 21+ (built and run on JDK 27)
- Maven 3.9+
- Node 20+ and npm (the Maven build invokes them)
- PostgreSQL running on `localhost:5432`

## One-time database setup

```bash
psql -U postgres -c "CREATE ROLE slotbooking WITH LOGIN PASSWORD 'slotbooking';"
```

```bash
psql -U postgres -c "CREATE DATABASE slotbooking OWNER slotbooking;" -c "CREATE DATABASE slotbooking_test OWNER slotbooking;"
```

Override the defaults with `DB_URL`, `DB_USER`, `DB_PASSWORD` if yours differ.
Flyway creates the schema on first start; no manual DDL is needed.

## Build and run

```bash
cd backend && mvn clean package
```

```bash
java -jar backend/target/slot-booking-0.0.1-SNAPSHOT.jar
```

Then open <http://localhost:8080>.

`mvn package` also runs `npm install && npm run build` in `frontend/` and folds the
built assets into the jar. For a backend-only build, add `-Dskip.frontend=true`.

### Frontend hot reload (optional)

```bash
cd frontend && npm run dev
```

Serves on `:5173` and proxies `/api` to `:8080`. This is a convenience for UI work;
the deployable artefact is still the single jar on `:8080`.

## API

Every mutating call needs an `X-User-Id` header (standing in for authentication).

| Method | Path | Behaviour |
|---|---|---|
| `GET` | `/api/users` | Demo users for the picker |
| `GET` | `/api/slots?date=yyyy-MM-dd` | A day's slots; defaults to today |
| `POST` | `/api/bookings` | Hold a slot -> `201`, starts the TTL |
| `POST` | `/api/bookings/{id}/pay` | Mock charge -> confirmed, or still held on decline |
| `POST` | `/api/bookings/{id}/cancel` | Cancel a confirmed booking, or release a hold |
| `GET` | `/api/bookings` | The caller's bookings |

`/pay` accepts an optional `{"simulate": "success" | "fail"}` to force the mocked
gateway's outcome. The UI exposes this as a "Simulate a declined payment" toggle.

### Walkthrough

```bash
ALICE=11111111-1111-1111-1111-111111111111; BOB=22222222-2222-2222-2222-222222222222; API=http://localhost:8080/api
SLOT=$(curl -s "$API/slots?date=$(date -v+1d +%F)" | python3 -c "import json,sys;print(next(s['id'] for s in json.load(sys.stdin)['slots'] if s['bookable']))")
BOOKING=$(curl -s -X POST "$API/bookings" -H 'Content-Type: application/json' -H "X-User-Id: $ALICE" -d "{\"slotId\":\"$SLOT\"}" | python3 -c "import json,sys;print(json.load(sys.stdin)['id'])")
curl -s -X POST "$API/bookings" -H 'Content-Type: application/json' -H "X-User-Id: $BOB" -d "{\"slotId\":\"$SLOT\"}"   # 409 SLOT_HELD
curl -s -X POST "$API/bookings/$BOOKING/pay" -H 'Content-Type: application/json' -H "X-User-Id: $ALICE" -d '{"simulate":"fail"}'     # declined, still HELD
curl -s -X POST "$API/bookings/$BOOKING/pay" -H 'Content-Type: application/json' -H "X-User-Id: $ALICE" -d '{"simulate":"success"}'  # CONFIRMED
curl -s -X POST "$API/bookings/$BOOKING/cancel" -H "X-User-Id: $ALICE"                                     # slot reopens
```

### Error codes

Errors are RFC 7807 problem documents carrying a stable `code`:

| Code | Status | Meaning |
|---|---|---|
| `SLOT_IN_PAST` | 409 | The slot has already started |
| `SLOT_CONFIRMED` | 409 | Already booked by someone |
| `SLOT_HELD` | 409 | Held by another user, hold still live |
| `ALREADY_BOOKED_BY_YOU` | 409 | You already hold or own this slot |
| `SLOT_UNAVAILABLE` | 409 | Lost a concurrent race (unique-index backstop) |
| `HOLD_EXPIRED` | 409 | The TTL lapsed; any charge was refunded |
| `INVALID_BOOKING_STATE` | 409 | Illegal transition for the booking's state |
| `NOT_YOUR_BOOKING` | 403 | The booking belongs to another user |
| `UNKNOWN_USER` | 401 | Missing or unrecognised `X-User-Id` |
| `NOT_FOUND` | 404 | No such slot or booking |

## Configuration

All in `backend/src/main/resources/application.yml`:

| Key | Default | Meaning |
|---|---|---|
| `booking.hold-ttl` | `PT5M` | How long a hold survives before the slot reopens |
| `booking.timezone` | `Asia/Kolkata` | Timezone for business hours and time labels |
| `booking.business-hours.start` / `.end` | `09:00` / `18:00` | Daily window |
| `booking.slot-duration` | `PT30M` | Slot length |
| `booking.horizon-days` | `7` | How far ahead slots are generated |
| `booking.price` | `500.00` | Charged per slot |
| `booking.payment.failure-rate` | `0.0` | Raise to make the mock gateway decline |

## Design notes

- **`slot` is inventory, `booking` is the attempt.** Cancelling a confirmed booking
  returns the slot to `OPEN` while the booking row survives as history.
- **One slot, one user** is enforced by Postgres, not just by application code:
  a partial unique index (`uniq_active_booking_per_slot`) makes a second live booking
  on a slot physically impossible.
- **Hold expiry is lazy *and* swept.** Reads and transitions treat a lapsed hold as
  `OPEN` immediately; a background sweeper only tidies up. Relying on the sweeper alone
  would leave a window where an expired hold still looked taken.
- **Slot generation is idempotent** — it inserts only missing start times, so running it
  at every startup and nightly never duplicates.

## Tests

```bash
cd backend && mvn verify
```

30 tests. The ones that matter:

- **20 threads race for one slot** — exactly one wins, the other 19 get a conflict
  code, and the database ends with exactly one live booking.
- **A charge that lands after the hold lapsed** — a stub gateway pushes the clock past
  the TTL mid-charge; the slot is *not* confirmed and the money is refunded.
- **TTL expiry** — driven by a mutable test clock, so it runs in milliseconds rather
  than waiting five minutes.
- Lazy reclaim without the sweeper, declined-then-retry, cancel-reopens-slot, and the
  sanity checks above.

Integration tests use the real `slotbooking_test` database (Docker isn't required, and
Testcontainers is deliberately not used). They truncate between tests, so point them at
a throwaway database.

## Verifying by hand

Open <http://localhost:8080> in two windows and pick a different user in each:

1. Book a slot in window A — a payment modal opens with a live countdown.
2. Window B shows the slot as *Held* within 5 seconds and refuses a click on it.
3. Toggle *Simulate a declined payment* and pay — the error shows, the hold survives.
4. Pay for real — both windows show it *Booked*.
5. Cancel it — the slot reopens and window B can take it.

To watch a hold expire without waiting, start with `--booking.hold-ttl=PT20S`.
