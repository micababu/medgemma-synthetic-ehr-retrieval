# Can MedGemma 2 retrieve the right patient record?

[**Read the three-page experiment report (PDF)**](MedGemma2_Experiment.pdf)

On the same 80 questions about 10 fictional patients, MedGemma 2 E4B gave **55 fully correct answers using predefined record functions (68.8%)** and **15 using model-written SQL (18.8%)**. Neither workflow answered all eight questions correctly for any patient.

![Comparison of successful tool calls, valid answers, correct record IDs and fully correct answers across the two workflows](figures/comparison.png)

## Why a successful query can still give a wrong answer

One question asked for a patient's latest eligible HbA1c result. The SQL workflow retrieved a different patient's record and ultimately reported an empty result. The record-function workflow returned the requested patient's measurement and record ID. Page 3 of the report walks through the timeline.

## Explore the results

- [Chart of correct answers by question type](figures/question_families.png)
- [Results for each of the ten patients (CSV)](results/patient_results.csv)
- [Results for each of the eight question types (CSV)](results/family_results.csv)
- [Download the standalone HTML report](https://raw.githubusercontent.com/micababu/medgemma-synthetic-ehr-retrieval/main/RESULTS.html)

## What was measured

Both workflows used the same BF16 model and generation settings. Each attempted eight questions per patient. A fully correct answer required the requested record IDs and all required field values. Failures stayed in the denominator. Five original answers were lost during a Colab disconnect and replaced under a predeclared rule. Counting the five missing originals as failures gives **15/80** for SQL and **53/80** for record functions.

This was a development experiment with repeated questions within patients. It did not evaluate real patients or establish clinical safety. The technical files and original run records are preserved separately from this reader-facing release.
