Fix the format of date, amount and note in these spreadsheet rows. Do not touch vendor or category.

date: always YYYY-MM-DD, year 2026.
- 03/14/2026 -> 2026-03-14 (month first)
- 3/14/26 -> 2026-03-14 (month first)
- 23/9/2026 -> 2026-09-23 (first number is over 12, so it is the day)
- 2026.03.14 -> 2026-03-14
- 20261002 -> 2026-10-02 (digits are year, month, day)
- 14 Mar 2026 -> 2026-03-14
- March 14, 2026 -> 2026-03-14

amount: digits and a dot, exactly two decimals.
- $1,817.65 -> 1817.65
- 1817.65 USD -> 1817.65
- USD 12.30 -> 12.30
- $ 12.30 -> 12.30
- 12.3 -> 12.30
- 12.340 -> 12.34
If amount holds a word and category holds a number, swap the two values.

note: only remove quotes “ ” " and outer spaces. Keep the words: auto-pay, paid by card, monthly, gift, reimbursable, receipt attached, shared with roommate stay as they are. Keep an empty note empty.

A row with an empty id is junk: add the key "drop": true to that row object, like {"id": "", ..., "drop": true}. Never write the word drop inside a column. Never change an id. Return every row, in order, as a JSON array only.
