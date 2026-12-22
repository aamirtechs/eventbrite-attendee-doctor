# Good first issues

Seeded issues for new contributors. File each one on GitHub with
the `good first issue` and `help wanted` labels.

## 1. Add a second-file diff mode

Title: Add a diff mode comparing two attendee exports

Description: Add a `--diff OLD.csv` flag that compares two
exports by attendee id (falling back to order plus email)
and reports attendees added, attendees removed, and
attendees whose status, ticket type, or checked-in flag
changed since the old export. A weekly registration
cleanup then answers "who signed up, who refunded, and
who transferred" without a spreadsheet VLOOKUP session.
The normal audit of the new file still runs.

Difficulty: Medium

Acceptance criteria: diffing the sample against the clean
file lists the added and removed attendee ids; a status
change on a shared id is reported with old and new
values; JSON gains a `diff` block; running without
`--diff` is byte-identical to today; tests cover added,
removed, changed and unchanged.

## 2. Break no-show patterns down by registration lead time

Title: Report no-show rate by how early people registered

Description: The summary breaks no-shows down by ticket
type, but not by when people registered, so the classic
pattern of last-minute free signups never showing hides
inside the ticket totals. Report registrations,
check-ins, and no-show rate in lead-time buckets (same
day, 1 to 7 days, 8 to 30 days, over 30 days before the
event) in the text and JSON reports. That is the table
that decides when reminders go out.

Difficulty: Easy

Acceptance criteria: a fixture with known order dates
reports the exact bucket counts and rates; files without
order dates or an event start report exactly as before;
JSON gains a `by_lead_time` block only when both columns
exist; tests cover the buckets and the absent columns.

## 3. Emit a cleaned door list

Title: Add a --door-list flag writing the check-in list

Description: The audit flags refunded and canceled
attendees still on the export, but the organizer still
has to build the door list by hand. Add a
`--door-list FILE` flag that writes a CSV of live
registrations only (name, email, ticket type, order,
attendee id), sorted by last name, with duplicate
registrations collapsed to one row each. The audit report
itself is unchanged.

Difficulty: Medium

Acceptance criteria: running on the sample writes a door
list with no refunded or canceled rows and no exact
duplicates; the row count matches live registrations
minus collapsed duplicates; running without the flag is
byte-identical to today; tests cover the sample, the
clean file, and a file with no attendee ids.

## 4. Warn on buyers whose whole order never showed

Title: Flag orders where nobody checked in

Description: The audit flags high no-show ticket types,
but not the group order behind them: a buyer who took
six seats and brought nobody is a different problem from
six strangers drifting away, and it is the order worth a
personal follow-up. Add a warning when one order has at
least three live attendees and none of them checked in
after the event, naming the buyer and the order.

Difficulty: Easy

Acceptance criteria: a fixture with a six-seat order and
zero check-ins warns once naming the order; orders under
three seats and orders with any check-in do not warn;
the warning does not fire before the event; tests cover
all three cases and the bundled samples report exactly
as before apart from any new warning the sample earns.
