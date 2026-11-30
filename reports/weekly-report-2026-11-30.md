# Weekly ESM discovery report

Generated: 2026-11-30 21:32:13 UTC
Input: `output/triage_v3.csv`
Model: qwen3-30b-a3b-instruct-2507 v4

## Summary

- Records fetched for triage: 62
- Successful classifications: 62
- Relevant ESM/EMA candidates: 49
  - with open-data evidence (listed below): 2
  - with an OSF view-only data link only (listed below): 1
  - without open-data evidence (not listed): 46
- Excluded as irrelevant: 13
- API or parse errors: 0

Source counts:

| Source | Records |
| --- | ---: |
| openalex | 56 |
| openalex+osf_psyarxiv | 4 |
| osf_psyarxiv | 2 |

## Open-data candidates

- **[Data and analysis code for: Fears of Evaluation and Emotion Regulation in Adolescents' Daily Life – An EMA Study (revised analyses)](https://doi.org/10.5281/zenodo.24652515)**
  - Date: 2026-11-29 | Source: openalex | Confidence: 0.95
  - Evidence: LLM: explicit open data in abstract
  - Reason: Abstract explicitly states that the repository contains the data for an EMA study, and the data are publicly available.
- **[Data and code for: Momentary Fluctuations in Suicidal Planning and the Mediating Role of Negative Affect in the Relationship Between Suicidal Ideation and Planning](https://doi.org/10.5281/zenodo.24504602)**
  - Date: 2026-11-24 | Source: openalex | Confidence: 0.95
  - Evidence: LLM: explicit open data in abstract
  - Reason: Abstract explicitly states anonymized data are included in a zip file and available, with README detailing access and structure; EMA data collected over 28 days with six daily assessments per participant; original human-subject data collection with reusable dataset.

## Declared data, OSF view-only link

- **[Momentary Emotion Differentiation: A Theory-Consistent Index that is Disambiguated from Momentary Affect](https://doi.org/10.31234/osf.io/kcygm_v1)**
  - Date: 2026-11-23 | Source: openalex+osf_psyarxiv | Confidence: 0.85
  - Evidence: OSF view-only link (review access, may not be public): https://osf.io/jvf58/overview?view_only=88f4e531addb4ba3ac9aab146c938841
  - Reason: Original EMA study with repeated daily measurements; dataset described as reusable; R code provided but no explicit data access statement in abstract
  - Also: https://doi.org/10.31234/osf.io/kcygm

## Excluded records

Excluded records: 13. They remain in the triage CSV for audit and prompt review.
## API and parsing errors

None.

