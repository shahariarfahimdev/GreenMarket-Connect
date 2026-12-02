# Data model — proposed Airtable structure

This describes the intended prototype, not a verified export of the Airtable base.

## Tables and important fields

| Table | Primary / important fields | Links |
|---|---|---|
| Vendors | Vendor ID, business name, contact name, email, phone, product type, status | Participation |
| Markets | Market ID, name, borough, location, operating day, capacity | Market Dates, Booths |
| Market Dates | Market Date ID, date, status, lead | Market, Participation |
| Participation | Participation ID, status (Invited/Confirmed/Attended/Cancelled/Absent), check-in, notes | Vendor, Market Date |
| Booths | Booth ID, booth label, size, utilities | Market, Assignments |
| Assignments | Assignment ID, status | Participation, Booth |

## Logical relationships

- One market has many dates.
- Each market date belongs to exactly one market location.
- One vendor can have many participation records.
- Each participation record links exactly one vendor to exactly one market date.
- A date can have many participating vendors.
- A booth belongs to one market, while assignments can change from date to date.
- Each assignment references a participation record and a booth.

## Integrity rules to implement and test

1. Reject two active participation rows with the same **Vendor + Market Date** combination.
2. Reject two active assignments of the same **Booth + Market Date** combination.
3. Ensure the assigned booth's market matches the participation record's market.
4. Never count cancelled vendors as confirmed attendance.
5. Restrict access to phone numbers and emails.
6. Track status updates without overwriting historical attendance.

## Useful views

- **Upcoming market dates**, grouped by market
- **Vendors by product type**, with search and filters
- **Attendance for selected date**, with confirmation status
- **Available booths**, filtered by date and market
- **Participation history**, filtered by vendor and season

## Sample records

See `examples/fictional-sample-data.csv`; all entries are invented. Import only into a test base.
