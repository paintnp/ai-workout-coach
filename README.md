# AI Workout Coach

A portable, conversational workout-coaching system and a real-world training log, by Labhesh Patel.

From August 12 to December 25, 2026: 99 distinct logged training dates and 605 exercise records. The program includes resistance training, cardiovascular intervals, mobility, core work and recovery. The log is an example of one person's training, not a prescription.

## Start in five minutes

1. Download this repository (Code → Download ZIP), then unzip.
2. Start a new conversation or project in your preferred AI assistant. Paste the entire [coaching prompt](WORKOUT_COACH_PROMPT.md) into the conversation or project instructions.
3. Upload [exercise_buffet.csv](exercise_buffet.csv), [starter_workout_log.csv](starter_workout_log.csv), and optionally [starter_coach_state.json](starter_coach_state.json). The [example log](workout_log_aug-dec_2026.csv) demonstrates how real sessions are recorded; keep it separate from your personal history.
4. Tell the coach your experience, goals, available time and anything relevant to safe exercise selection. Upload photos of your gym or home equipment (without identifiable bystanders or personal information), or list the equipment in text. Review the resulting equipment inventory, then ask it to propose your first session.
5. At the gym, send the actual sets as you finish. Say “close it out” to finalize and request your updated files. Save them somewhere you control and upload the latest versions next time.

Open the [Excel log](Workout_Log_Aug-Dec_2026_Public.xlsx) if you prefer a spreadsheet. The coach prompt and starters are intended for a new user; do not use the example as their training history.

No special application, wearable, paid API or programming experience required. File persistence and sending email depend on the assistant's actual tools; the workflow includes a manual fallback.

## What's included

| File | Purpose |
|---|---|
| WORKOUT_COACH_PROMPT.md | Copy-paste system of instructions for the coach |
| WORKFLOW.md | Session lifecycle, example messages, persistence and review |
| exercise_buffet.csv | 210 exercise options with equipment, movement categories, reference ranges and coaching cues where applicable |
| DATA_DICTIONARY.md | Meaning of each log field and load conventions |
| starter_*.csv and starter_*.json | Blank log, portable state and manifest |
| workout_log_aug-dec_2026.csv and Workout_Log_Aug-Dec_2026_Public.xlsx | Sanitized complete training log in CSV and Excel |
| LICENSE_PROPOSAL.md | Proposed open licenses for review before publication |

## Training philosophy

A repeatable set of movement patterns makes progression visible; variation should serve a purpose, not make every session random. Typically use one or two progressively heavier warm-up sets, then two challenging working sets when appropriate. Technical failure means stopping when another controlled rep with the intended form and range is not possible, rather than forcing an ugly rep. A typical working range is 5–8 for familiar lifts, with higher ranges for accessories, lighter work and other goals. If clean reps reach 12 or more, consider a small load increase next time; never increase automatically when form, effort, recovery or symptoms argue otherwise.

This is a personal preference, not a universal requirement. New lifters, high-risk lifts, unfamiliar movements and fatigued sessions generally benefit from leaving reps in reserve. A meta-analysis found that failure is not necessary for strength or muscle growth; see [Grgic et al., 2022](https://pubmed.ncbi.nlm.nih.gov/33497853/). Use safeties or a spotter for appropriate lifts, stop for pain or unsafe form, and seek professional guidance for individual limitations. No requirement to train every day. Recovery is part of the program.

## Reading my example

The baseline push-up record on August 12 was eight reps, with an elbow pinch. On December 21 I recorded 57 in 60 seconds, stopped at the time limit with a few reps left, then performed 15 in a second set. These are different test conditions, not a standardized before-and-after experiment.

All 605 dated exercise records in the final master workout log are included, including skipped/deferred entries and historical uncertainty. 99 dates means dates with recorded activity, not necessarily distinct gym visits. Monthly counts: August 20 (from the 12th), September 18, October 20, November 18, December 23 (through the 25th). Historical load notation and effort descriptions are preserved, but some early values and warm-ups were not reported. Machine stack numbers, assistance and added plates are not directly comparable. Personal health details and internal/private worksheets were excluded. This is self-reported training data, not a scientific dataset.

## Contributing

Suggest corrections to the schema, safer coaching defaults, clearer exercise names or equipment-independent variations. Don't upload anyone's private training or health records without their explicit consent. Keep suggestions evidence-informed and avoid unsupported promises.
