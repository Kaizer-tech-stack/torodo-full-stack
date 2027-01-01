# Bug log

Write one row per bug you fixed. A "bug" is one root cause; one complaint can point to two bugs,
and two complaints can point to the same bug.

| #   | Complaint(s) | Symptom (what people saw) | Root cause (file, function, why it was wrong) | Fix | Test that proves it            |
| --- | ------------ | ------------------------- | --------------------------------------------- | --- | ------------------------------ |
| 1   | C?           |                           |                                               |     | `test/...test.js`: "test name" |

## The migration I added

File name, what it creates, and why a check in JavaScript alone could not stop double bookings.

## Replay results

- Self-check day 2026-11-28: paste the last line printed by `npm run replay -- data/replay-2026-11-28.jsonl`.
- Proof day 2026-12-05: paste the `fingerprint` line.

## One thing I learned

Two or three sentences.

| 2 | Customer (Mehul)|The customer reported that every Fri-sat open till 12 but the site does not show any 11 pm slot on Saturday. | The issue was caused by the closes time of venue is 23 not 24 and the files where you can locate the bug is data/venues.json | I updated the date closes 23 to 24 | test/slots.test.js = 'VN-C1 on a Saturday also has the late 23:00 slot'|

## The migration I added

No new database migration was added because my assigned fix the C2 involved slot availability.

## Replay results

- Self-check day 2026-11-28: line 27 at 2026-11-28T06:13:27+05:30: grid PL-F1 2026-12-11: slot statuses or prices differ.
- Proof day 2026-12-05: fingerprint 2d2a21d64d.

## One thing I learned

While working on this project, I learned that fixing a bug requires understanding its root cause instead of just changing the code immediately. I also learned that testing is important because it helps verify whether the changes work correctly and whether the existing features are still functioning.
