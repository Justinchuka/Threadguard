# The Meter (estimate method)

Read this at step 5 of the opening flow and whenever you run "thread check".

All weights below are **Assumed** design values, not measured facts. They exist to give a sensible estimate, not an exact count. Always label the result an estimate.

## The two signals
1. **Character signal.** Estimate the total characters in the thread, then divide by the budget.
2. **Exchange signal.** Count back-and-forth exchanges (one user message plus one reply), then divide by the exchange budget.

**Budget:** 200,000 characters is 100%. 33 exchanges is about 100%. (30 exchanges is about 90%.)

**Final percentage = the higher of the two signals.** Use the higher one because a thread can be long in either way.

## Estimating characters (you cannot count, so estimate)
Use these rough units:

| Item | Characters (estimate) |
|---|---|
| One short chat message | 200 to 400 |
| One normal paragraph | about 600 |
| One long reply (a screenful or more) | 1,500 to 3,000 |
| A very long reply or document you wrote | 5,000 to 15,000 |
| Pasted text | its real length; 1 page is about 3,000 |
| Attached PDF, per page | about 3,000 |
| Attached image | about 5,000 (images cost more than they look) |
| Large tool or search output | its real length |
| Code block | its real length |

Add them up across the whole thread, both sides.

A word is about 6 characters including the space. So 200,000 characters is about 33,000 words.

## Weighing heavy items
List heavy items separately (big pastes, attachments, very long replies). They can push the estimate past the exchange count. If one item is more than 20% of the budget, say so in the check.

## Thresholds
| Percent | Level |
|---|---|
| under 50 | Plenty of room |
| 50 to 69 | Midway (first reminder) |
| 70 to 89 | Heads-up (second reminder) |
| 90 to 99 | Wrap up soon (third strike) |
| 100 and over | Past the point |

## Worked examples (illustrative)
**A.** 12 exchanges, all short, no files. Characters: 24 x 300 = about 7,200, so 4%. Exchanges: 12/33 = 36%. Final: 36%. Plenty of room.

**B.** 8 exchanges, one 40-page PDF attached. Characters: 40 x 3,000 = 120,000 plus chat about 6,000 = 126,000, so 63%. Exchanges: 24%. Final: 63%. Midway, driven by the PDF.

**C.** 31 exchanges, mixed. Exchanges: 94%. Characters estimated at 150,000, so 75%. Final: 94%. Wrap up.

## Honesty rules
- Say "estimate" every time.
- If unsure, round up and say you are unsure.
- If the platform shows its own usage or context meter, tell the user that meter is the real authority.
- Do not pretend precision. "About 60%" beats "61.4%".
