# Good first issues

Seeded issues for new contributors. File each one on GitHub with
the `good first issue` and `help wanted` labels.

## 1. Add a Matrixify customers alias set

Title: Add Matrixify column aliases to the header map

Description: Matrixify customer exports use their own
column names, for example `Email`, `First Name`,
`Last Name`, `Accepts Email Marketing`, `Tags`,
`Tax Exempt` and address columns prefixed with
`Address:`. Add a Matrixify alias set to
`FIELD_HEADERS` so a Matrixify export audits without
renaming columns first. Map only the default address
(the first address row per customer); extra address
rows should not be reported as duplicate customers.

Difficulty: Easy

Acceptance criteria: a Matrixify-style fixture audits
with no missing-column error; a customer with a
second address row is not flagged as a duplicate;
the clean, warnings-only and sample files report
exactly as before; README and CHANGELOG note the
alias set; tests cover the fixture and the extra
address row.

## 2. Report consent coverage by country

Title: Break email and SMS consent down by country

Description: The summary reports overall consent
counts, but consent rules differ by market. Add a
per-country breakdown of customers, email consent
and SMS consent to the text and JSON reports, using
the default address country and an `(none)` bucket
for customers without one. A store can then see at a
glance that, say, its CA list is 80 percent consented
while its US list is 30 percent.

Difficulty: Easy

Acceptance criteria: a fixture with two countries
reports the exact per-country counts; customers with
no country land in `(none)`; JSON gains a
`consent_by_country` block; existing findings are
unchanged; tests cover the empty file and a
single-country file.

## 3. Add a second-file diff mode

Title: Add a diff mode comparing two customer exports

Description: Add a `--diff OLD.csv` flag that
compares two exports by email (case-insensitive) and
reports customers added, customers removed, and
customers whose Accepts Email Marketing, Accepts SMS
Marketing, Total Orders or Tags changed. Monthly
exports then answer "who unsubscribed and who is
new" without a spreadsheet VLOOKUP session. The
normal audit of the new file still runs.

Difficulty: Medium

Acceptance criteria: diffing the sample against the
clean file lists the added and removed emails; a
consent change on a shared customer is reported with
old and new values; JSON gains a `diff` block;
running without `--diff` is byte-identical to today;
tests cover added, removed, changed and unchanged.

## 4. Warn on role and disposable email addresses

Title: Flag role-based and disposable email domains

Description: Addresses like `info@`, `sales@` and
`support@` rarely belong to one shopper, and
disposable domains bounce or vanish before a second
campaign. Add warnings for a small built-in list of
role local parts and well-known disposable domains,
kept deliberately short and documented, so the list
can be reviewed in one screen. This is a warning,
never an error: some B2B customers legitimately buy
through a shared inbox.

Difficulty: Easy

Acceptance criteria: `info@example.com` warns as a
role address and `jane@example.com` does not; a
listed disposable domain warns; the lists live in one
place with a comment on how to extend them; README
documents both codes; tests cover a role address, a
disposable domain and a normal address.
