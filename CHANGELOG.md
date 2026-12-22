# Changelog

## 1.0.0 - 2026-12-22

Initial release.

* Offline audit of one Eventbrite attendee CSV export,
  one attendee per row. Only one of Attendee Email,
  Order #, or Ticket Type is required; a file with none
  is rejected with exit 2. Header matching is
  case-insensitive and folds underscores, hyphens,
  hashes, and parentheses to spaces, with aliases for
  common export spellings (Barcode, Registered, Ticket,
  Gross, and similar). Custom-question columns are read
  from unmapped headers carrying a question mark or
  starting with Question or Answer, or named with
  --question-columns. Absent optional columns switch
  their checks off.
* Dates accept ISO 8601 and common export forms. A value
  with an explicit UTC offset or Z converts to UTC; a
  value with no offset reads as written. Money accepts
  currency symbols and codes, thousands commas,
  accounting parentheses, and the word Free as zero.
* Errors: refunded, canceled, transferred, or abandoned
  tickets marked checked in, no-shows marked checked in,
  missing or invalid attendee email, invalid buyer
  email, missing attendee name, duplicate attendee ids,
  one order with two buyers, quantity against attendee
  rows on attendee-level exports, orders with no
  attendee, zero quantity, negative price, price
  against --ticket-price expectations, live
  registrations over capacity, registrations after the
  event ended, check-ins before the order, unreadable
  dates, prices, quantities and checked-in flags,
  malformed rows.
* Warnings: refunded or canceled attendees still listed,
  duplicate registrations, one inbox over the ticket
  limit, one email under several names, typo, disposable
  and role emails, placeholder names, missing or short
  phone numbers, blank custom-question answers, missing
  ticket type, unknown statuses, free-named tickets
  charged for, paid-named tickets at $0, one ticket type
  at several prices, order totals disagreeing with
  ticket prices, late and future registrations,
  check-ins before the event, high no-show ticket types
  and the free against paid no-show gap after the event,
  near capacity. Dead and waitlisted rows skip the
  checks that only matter for someone who will attend.
* Report: event name and start, live registrations,
  orders, unique emails, checked-in, refunded or
  canceled and waitlisted counts, free against paid,
  ticket revenue, health score (100 minus (100 times
  errors plus 20 times warnings) divided by attendees,
  floored at 0), per-ticket-type registrations,
  check-ins, no-show rate and revenue, findings by code,
  findings grouped by code.
* Flags: `--format text|json|csv`, `--json`, `--check`,
  `--strict`, `--fail-on error|warning|never`,
  `--capacity`, `--ticket-price`, 
  `--max-tickets-per-email`, `--no-show-threshold`,
  `--min-group`, `--late-registration-hours`,
  `--price-tolerance`, `--question-columns`, `--as-of`,
  `--verbose`, `--max-examples`, `--out`. Exit codes 0
  clean at the fail level, 1 findings at or above it, 2
  file or usage error.
* Samples: `examples/clean.csv` (8 attendees, health
  100, exit 0), `examples/warnings-only.csv` (12
  attendees, 0 errors, 11 warnings, health 82, exit 0 by
  default and 1 with `--strict`), `examples/sample.csv`
  (34 data rows, one malformed, 33 attendees, 16 errors,
  19 warnings, health 40, exit 1), all run with
  `--as-of 2026-12-22`.
* Judgment calls: quantity is judged only on exports
  carrying attendee ids, since an orders export has one
  row per order; refunded or canceled attendees still on
  the export warn rather than error, since keeping them
  off the door list is the organizer's step; duplicate
  name, email, and ticket registrations warn, since
  seats bought under one name are sometimes intended;
  waitlisted rows are not live and do not fill capacity;
  thresholds are strict where a rate is concerned, at
  the limit flags for no-show and near capacity.
* Browser demo at
  https://aamirtechs.github.io/eventbrite-attendee-doctor/
  with the sample preloaded, running fully in the browser
  with a report matching the CLI.
* Zero dependencies, Python 3.9 or newer. 89 tests.
