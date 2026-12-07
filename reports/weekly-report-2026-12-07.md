# Weekly ESM discovery report

Generated: 2026-12-07 22:01:58 UTC
Input: `output/triage_v3.csv`
Model: qwen3-30b-a3b-instruct-2507 v4

## Summary

- Records fetched for triage: 88
- Successful classifications: 88
- Relevant ESM/EMA candidates: 68
  - with open-data evidence (listed below): 4
  - with an OSF view-only data link only (listed below): 0
  - without open-data evidence (not listed): 64
- Excluded as irrelevant: 20
- API or parse errors: 0

Source counts:

| Source | Records |
| --- | ---: |
| openalex | 86 |
| openalex+osf_psyarxiv | 1 |
| osf_psyarxiv | 1 |

## Open-data candidates

- **[Protocol for Mobile Assessments of Daily Experiences and Cognitive Performance in the National Study of Daily Experiences](https://doi.org/10.21203/rs.3.rs-11933890/v1)**
  - Date: 2026-12-02 | Source: openalex | Confidence: 0.95
  - Evidence: LLM: explicit open data in abstract
  - Reason: Abstract explicitly states the NSDE is the largest and longest-running publicly accessible daily diary study in the US and describes a 14-day mobile protocol with repeated measurements; data from the Refresher cohort are already collected and accessible.
- **[Within- and between-person associations of core self-evaluation and core affect with domineering and abandoning coach behaviour: an intensive longitudinal study of coach- and athlete-rated coach behaviour](https://doi.org/10.48804/nddv2s)**
  - Date: 2026-12-02 | Source: openalex | Confidence: 0.95
  - Evidence: LLM: explicit open data in abstract
  - Reason: Abstract explicitly states that the final dataset is included and available, with no access restrictions mentioned.
- **[CueBand crossover trial dataset: wearable versus smartphone haptic cueing for drooling in Parkinson's disease](https://doi.org/10.25398/rd.northumbria.35144653)**
  - Date: 2026-11-30 | Source: openalex | Confidence: 0.95
  - Evidence: LLM: explicit open data in abstract
  - Reason: Abstract explicitly states the dataset is anonymized and publicly available, with named files and a data dictionary; includes repeated daily measurements via diary and device data, and specifies open access to participant-level data.
- **[Data supporting the publication: Exploring the correlation between continuous wearable sensor data, emotional arousal and lifestyle: an observational study](https://doi.org/10.4121/20eb4306-590f-46aa-8884-7769390c8034)**
  - Date: 2026-11-30 | Source: openalex | Confidence: 0.95
  - Evidence: LLM: explicit open data in abstract
  - Reason: Abstract explicitly states the dataset is public and includes processed wearable data, EMA prompts, and questionnaires from a two-week ambulatory study with 32 adults, with clear description of data components and availability.

## Declared data, OSF view-only link

None.

## Excluded records

Excluded records: 20. They remain in the triage CSV for audit and prompt review.
## API and parsing errors

None.

