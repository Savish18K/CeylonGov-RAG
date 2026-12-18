# Pilot: S1 (links on) against S2 (links off)

| Item | Detail |
|---|---|
| Date | 18 December 2026 |
| Code | Frozen tag `linkreader-v1` (commit `ab0279b`). `govrag/` was not changed after the tag (`git diff linkreader-v1 -- govrag` is empty) |
| Run ids | S1: `pilot-S1-b836ad`; S2: `pilot-S2-a69b82` (raw answers in `runs/run-pilot-*.jsonl`) |
| Model | `deepseek-flash`, temperature 0. **Model name returned: `deepseek-flash` for every answer in both runs** |
| Questions | 25 **author-made pilot questions** (`demo/pilot_questions.csv`), written by Claude from the gazettes for 9 change-list rows. No posts collected |
| Status | **Pilot only.** It is not the thesis experiment: the questions were written by someone who had read the instruments, and the marking was done by Claude alone |

## Method

- **Rows used:** the 9 change-list rows whose gazette is in the corpus and whose values I read from the gazette text: 7, 9, 10, 13, 14, 21, 22, 24 and 28. Rows 26 and 27 (Western Province business names) were left out for lack of time.
- **Questions:** 2 or 3 per row. Each has a date and the expected value from the gazette.
- **Same for both systems:** questions, search, model and settings.
- **Automatic marking** (`scripts/pilot.py`): an answer is *right* if the expected amount appears and no known out-of-date amount appears. A refusal is *refused*. Anything else is *wrong*, including listing several values without choosing.
- **Hand check:** Claude then read every answer marked wrong. The automatic marker made 2 mistakes, and 1 question was unclear (see "Hand-check changes").
- **Unit = change:** a system is right on a change only if all its questions are right.
- **Test:** exact two-sided sign test on the changes where the two systems differ.

## Results per change (after the hand check)

| Row | Change | Q | S1 right / wrong / refused | S2 right / wrong / refused | S1 change | S2 change |
|---|---|---|---|---|---|---|
| 7 | NIC fees 2022 (2301/41) | 3 | 3 / 0 / 0 | 2 / 1 / 0 | ✓ | ✗ |
| 9 | NIC certified copy etc. (2355/12) | 3 | 2 / 0 / 1 | 1 / 1 / 1 | ✗ | ✗ |
| 10 | NIC photo fee (2363/03) | 2 | 2 / 0 / 0 | 2 / 0 / 0 | ✓ | ✓ |
| 13 | Driving licence levies (2301/17) | 3 | 3 / 0 / 0 | 3 / 0 / 0 | ✓ | ✓ |
| 14 | Visitor and foreign licence levies (2463/04) | 2 | 2 / 0 / 0 | 0 / 2 / 0 | ✓ | ✗ |
| 21 | Company fees 2022 (2303/07) | 3 | 3 / 0 / 0 | 0 / 3 / 0 | ✓ | ✗ |
| 22 | Company fees 2026 (2496/03) | 3 | 3 / 0 / 0 | 0 / 3 / 0 | ✓ | ✗ |
| 24 | Beneficial ownership forms (2480/48) | 2 | 2 / 0 / 0 | 2 / 0 / 0 | ✓ | ✓ |
| 28 | Southern business places (2329/35) | 3 | 3 / 0 / 0 | 2 / 0 / 1 | ✓ | ✗ |
| **Total** | | **24** | **23 / 0 / 1** | **12 / 10 / 2** | **8 of 9** | **3 of 9** |

**Sign test (per change):** S1 wins 5 (rows 7, 14, 21, 22, 28), S2 wins 0, ties 4. Exact two-sided p = **0.0625**. This is **not below 0.05**. With only 9 changes, S1 would need 6 wins and 0 losses to pass. The pilot points in the claimed direction but does not pass the failure line.

**Automatic marking only (before the hand check):** S1 6 of 9 changes, S2 3 of 9, wins 3, losses 0, p = 0.25 (`runs/pilot-summary.json`).

**S1 refusal rate on answerable questions:** 1 of 24 (4%). The cap is 30%.

## Hand-check changes

| Q | Automatic mark | Hand mark | Reason |
|---|---|---|---|
| P07a (duplicate NIC) | S1 wrong, S2 wrong | S1 right, S2 right | Both give Rs 1,000 for a duplicate. Both also give Rs 500 for a *different* item (duplicate of an amended card), which the marker read as the old value |
| P07b (first NIC) | S2 wrong | S2 right | S2 gives Rs 200 and says that 2301/41 cancelled the old Rs 100 notice. It chose the current value |
| P14b (foreigner's licence) | both wrong | **removed** | The question was unclear: Rs 45,000 (item 13(a), new licence) and Rs 60,000 (item 12(b), conversion) both fit it. This is a fault in Claude's question |

## What the errors were

- **S2 wrong (10):** in 9 cases it listed the old and new values side by side and told the citizen to call 1919 (rows 7, 9, 14, 21, 22). In 1 case (P14c) the list included a fee that was not yet in force. S2 never gave only the out-of-date value. Its failure is not choosing.
- **S1 refusal (P09a, NIC certified copy):** gazette 2355/12 was not in the top 10 search results, so the model never saw it. This is a retrieval miss and appears in both systems.
- **S2 refusal (P28b):** this was not a search problem. The run log shows that S1 and S2 received the same ten items, all from 2329/35, and nothing was filtered out. S1 answered Rs 575 and S2 replied that it had no answer. The two prompts differ (S1 also gets the dates), but the exact cause was not tested.
- **Effect on the result:** the S1 win on row 28 therefore does not come from the in-force filter. If row 28 is counted as a tie, S1 has 4 wins and 0 losses, p = 0.125.
- **Correction (18 December 2026):** an earlier version of this file said that the P28b refusal was caused by different search results. That was wrong.

## Limits

- 9 changes is too few to pass the failure line, which needs 6–0 or 8–1.
- The questions were written by Claude after reading the gazettes, so they share the gazettes' words. Real questions may be harder to search.
- One marker (Claude), not two, and the marking was not blind.
- ChatGPT (S3) was not run.
