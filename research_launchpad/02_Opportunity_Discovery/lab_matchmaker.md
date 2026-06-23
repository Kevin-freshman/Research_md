# Lab Matchmaker

## Overview

The Lab Matchmaker is the core discovery engine of Research Launchpad. It analyzes a student's [[interest_assessment]] profile and [[profile_builder]] data, then surfaces the most relevant labs and research groups at their institution and beyond.

---

## Matching Algorithm Inputs

| Input Signal | Weight |
|---|---|
| Research domain interests (from assessment) | High |
| Skills self-rating (Python, wet lab, writing, etc.) | High |
| Year of study | Medium |
| Stated goals (grad school, curiosity, career) | Medium |
| Prior research experience | Low |
| Location / institution | Contextual |

---

## Match Result Card

Each match card displays:
- Lab name and PI (Principal Investigator)
- Department & university
- Research focus summary (2–3 sentences)
- **Match score** (displayed as a percentage or 1–5 star indicator)
- Open positions badge (if the lab is actively recruiting)
- Tags: methodology, subject area, techniques used
- Action buttons: **View Lab Profile** | **Save** | **Email PI**

---

## Filtering & Sorting

Students can refine results by:
- Institution (own university / other universities / national)
- Open positions only
- Research domain
- Techniques required (filter out labs requiring skills the student lacks)
- Lab size (small / medium / large)

---

## Feedback Loop

After a student contacts or dismisses a matched lab, the platform collects implicit feedback:
- "Not interested" → downweights similar matches
- "Contacted" → boosts similar domain matches
- "Joined this lab" → triggers milestone completion on [[progress_roadmap]]

---

## Data Sources

- Faculty-submitted [[lab_profile_pages]]
- University department directories (scraped / API)
- Faculty publication data (optional enrichment via Semantic Scholar API)

---

## Related Documents
- [[interest_assessment]]
- [[lab_profile_pages]]
- [[opportunity_feed]]
- [[cold_email_builder]]
- [[progress_roadmap]]
