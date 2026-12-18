# CeylonGov-RAG: data and results

This repository holds the data and evaluation materials for the final-year research project **CeylonGov-RAG** (Kuruppu, 2026). The project studies how a question-answering system can give the government rule that is **in force on the date asked**. It covers three Sri Lankan services: the National Identity Card (NIC), the driving licence and business registration. All materials are in English.

**This repository contains data and results only.** The source code is not published here.

## Files and links to the thesis

| File | What it is | Thesis section |
|---|---|---|
| `corpus/raw/` | The 16 gazettes (PDF) used by the system | 5.3 |
| `corpus/manifest.csv` | The gazette list: number, title, dates, service, source link, access date and SHA-256 checksum | 5.3 |
| `links/rule-change-links.csv` | The 12 amendment links that the link reader had to find, what it found, and whether each is right | 6.3 (Table 6.2), Appendix A |
| `results/link-reader-check.md` | Result of the link reader check | 6.3 |
| `questions/demonstration-questions-answers-marks.csv` | The 9 demonstration questions, with correct answers, the answers of both systems and marks | 6.4 (Table 6.3) |
| `questions/pilot-questions-answers-marks.csv` | The 25 pilot questions on 9 rule changes, with correct answers, the answers of both systems and marks | 6.5 (Table 6.4) |
| `results/pilot-results.md` | Result of the pilot | 6.5 |

## The two systems

- **S1:** amendment links on. Only items in force on the date asked go to the model.
- **S2:** amendment links off. There is no filter, and the model is not given the dates.

Both use the same gazettes, search and model (`deepseek-flash`, temperature 0).

## Main results

| Check | Result |
|---|---|
| Link reader: right gazette | 12 of 12 |
| Link reader: right item level | 10 of 12 |
| Demonstration: expected answers | S1 8 of 9, S2 3 of 9 |
| Pilot: changes fully right, after the hand check | S1 8 of 9, S2 3 of 9 |
| Pilot: sign test | 5 wins, 0 losses, p = 0.0625. **Not below 0.05** |

## How to read the data

- **Correct answers** are in Sri Lankan rupees and were read from the gazette in the `source_gazette` column.
- **Marks** are `right`, `wrong` or `refused`. An answer that lists several values without choosing one is `wrong`.
- **Pilot marks** are given twice: the automatic mark, and the final mark after the hand check. `hand_check_note` gives the reason for each change.
- **P14b** is marked `excluded`, because two fees fitted its wording. The pilot therefore counts 24 questions.
- **`commencement_date`** is empty when no separate start date was recorded. The publication date is then used.
- **`items_found`** uses plain numbers for schedule items and `r` for regulations or rules (`r20` is regulation 20).
- The CSV files are in UTF-8.

## Limits

- The link reader check is a **development result**. The rules were written while looking at these 16 gazettes.
- The pilot is **not** the full experiment in the thesis. It has only 9 changes, questions drafted by an AI assistant and reviewed by the author, one marker and no blind marking.
- No social media posts or personal data from citizens were collected.
- The result files mention paths such as `runs/`, `demo/`, `docs/`, `scripts/` and `govrag/`. These belong to the private code repository.

## Source of the gazettes

The gazettes are official publications of the Government of Sri Lanka, downloaded from `documents.gov.lk` and `drc.gov.lk`. The source link for each is in `corpus/manifest.csv`. They are included only so that the research can be checked. For current rules, use the official sites or call 1919.
