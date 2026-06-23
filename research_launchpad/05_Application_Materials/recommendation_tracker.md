# Recommendation Tracker

## Overview

The Recommendation Tracker helps students manage the often-stressful process of requesting, following up on, and confirming submission of recommendation letters — across multiple applications and multiple recommenders.

---

## The Problem It Solves

Students applying to multiple REUs, fellowships, or graduate programs frequently need 2–4 letters of recommendation per application, from potentially different recommenders. Tracking who has been asked, what they were sent, and whether they submitted is a significant organizational burden.

---

## Tracker Structure

Each entry in the tracker is a **Recommender × Application** pair.

### Recommender Record Fields

| Field | Description |
|---|---|
| Recommender name | Full name and title |
| Institution & department | Where they work |
| Email | For reference (not used to send on behalf) |
| Relationship | Lab supervisor / Course professor / Employer |
| Has agreed to write? | Yes / Pending / Declined |
| Overall status | In progress / Submitted / Confirmed |
| Notes | Any special context (e.g., "Prefers 6 weeks notice") |

---

### Application Assignment

Each recommender can be linked to one or more applications:

| Application | Deadline | Submission Method | Status |
|---|---|---|---|
| NSF REU – Marine Biology | 2025-02-01 | Online portal | Submitted ✓ |
| Goldwater Scholarship | 2025-01-16 | Email to dept. | Pending |
| Graduate Program – Stanford | 2024-12-01 | Application portal | Confirmed ✓ |

---

## Reminder System

Students set a "letter due" date per application. The tracker automatically generates:
- **Initial ask** reminder: 6–8 weeks before deadline
- **Materials reminder**: prompt to send recommender your CV, statement, and a summary of the ask
- **Follow-up** reminder: 2 weeks before deadline if status is still Pending
- **Thank you** reminder: 1 week after submission confirmation

---

## What to Send Your Recommender (Checklist)

- [ ] Current CV or academic resume
- [ ] Draft of research statement or personal statement
- [ ] Brief paragraph on why you're applying and why you chose them
- [ ] Specific points you'd like them to address (if appropriate)
- [ ] Deadline and submission instructions
- [ ] Your contact info and a thank-you note

---

## Related Documents
- [[cv_builder]]
- [[research_statement_builder]]
- [[application_checklist]]
- [[activity_dashboard]]
