# Link Reader Check Against the Change List (development pass)

| Item | Detail |
|---|---|
| Date | 18 December 2026 |
| System | v0.1.0, links from `runs/links-real.csv` |
| Method | Claude compared the extracted links with the change-list rows (from the project's context summary) by hand. The system never reads the change list (NFR1) |
| Status | **Development result.** The rules were improved while looking at these gazettes. It is not an independent test |

## Rows whose acting gazette is in the corpus

| Row | Change list says | Link reader found | Gazette right | Item level right |
|---|---|---|---|---|
| 7 | 2301/41 rescinds 2083/25 (replaces all) | 2301/41 → 2083/25, whole, rescind, from 2022-11-01 | ✓ | ✓ |
| 9 | 2355/12 amends regs 20 and 25 of 2021/28 | 2355/12 → 2021/28 `r20` and `r25`, substitute | ✓ | ✓ |
| 10 | 2363/03 rescinds 1965/33 (replaces all) | whole, rescind | ✓ | ✓ |
| 13 | 2301/17 rescinds 1594/27 (replaces all) | whole, rescind | ✓ | ✓ |
| 14 | 2463/04 replaces items 12 to 14 of 2301/17 | items 12, 13, 14, substitute, from 2025-11-17 | ✓ | ✓ |
| 15 | 2306/02 rescinds 1722/27 (different subject, trap row) | whole, rescind | ✓ | ✓ |
| 21 | 2303/07 amends 1990/12 (changes part) | 29 item links (rule 7, medium confidence) | ✓ | ✓ |
| 22 | 2496/03 amends 2303/07 (changes part) | 29 item links (rule 7, medium confidence) | ✓ | ✓ |
| 26 | 2118/57 amends 1829/32 (changes part) | whole, substitute | ✓ | ✗ too wide |
| 27a | 2335/13 rescinds fee rules in 1829/32 | whole, rescind | ✓ | ✗ too wide |
| 27b | 2335/13 rescinds 2118/57 | whole, rescind | ✓ | ✓ |
| 28 | 2329/35 amends rule 04 of 2143/58 | `r04`, amend | ✓ | ✓ |
| **Total** | 12 relations | | **12 / 12** | **10 / 12** |

Row 24 (2480/48, a new rule with a separate commencement order) has no amendment link, and none was found.

## Links not on the change list

| Link | Checked against the text |
|---|---|
| 2083/25 → 1922/25, rescind | "I hereby cancel the notification … Gazette No. 1922/25" — real |
| 1990/12 → 1791/18 (rule 7) | "Companies (fees) regulations, published in Extraordinary Gazette No. 1791/18 … amended" — real; same numbering not checked |
| 1990/12 → 1841/8 (rule 7) | "Societies (fees) regulations, published in Gazette No. 1841/8 … are hereby amended" — real; rule 7 also links company items to it, which is too wide |

## False links removed during development

| Wording | Why it was wrong | Fix (each has a test) |
|---|---|---|
| "Registration of Persons (Amendment) Act" (2021/28) | Title of an Act, not an action | `(Amendment)` ignored |
| "… 2355/12, which amended the Regulation … 2021/28, were approved by the Parliament" (2360/53) | Describes an earlier change | "which amended" ignored |
| "Amended fee (Excluding VAT)" (schedule headings) | Table heading | "Amended fee" ignored |
| "[regulation 2]" under "Schedule I" joined to the rescission sentence in 2301/17 | Sentence did not end at the SCHEDULE line | SCHEDULE line ends a sentence |
