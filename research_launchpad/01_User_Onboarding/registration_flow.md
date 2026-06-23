# Registration Flow

## Overview

The registration flow is the student's first experience with Research Launchpad. It must be fast, low-friction, and immediately signal the platform's value.

---

## Entry Points

- Direct sign-up via web or app
- University SSO (Single Sign-On) integration
- Invite link from a peer or faculty member

---

## Step-by-Step Flow

### Step 1 — Account Creation
**Fields:**
- Full name
- University email (used to verify institutional affiliation)
- Password (or SSO option)

**Logic:**
- Email domain is matched against a university database to auto-populate institution name.
- If domain is unrecognized, user manually enters their institution.

---

### Step 2 — Academic Profile Setup
**Fields:**
- Major / field of study
- Year of study (Freshman / Sophomore / Junior / Senior / Non-traditional)
- Expected graduation date
- GPA range *(optional, used for REU filtering)*
- Current coursework relevant to research *(free text or tag picker)*

---

### Step 3 — Research Background
**Fields:**
- Have you done research before? (Yes / No)
- If yes: briefly describe (free text, 200 chars max)
- Relevant skills (multi-select tags: Python, lab techniques, writing, statistics, etc.)

---

### Step 4 — Handoff
- Route to [[interest_assessment]] quiz
- Show progress bar: "Profile complete → Interests → Goals → Your matches"

---

## UX Guidelines

- Maximum 4 screens; each screen has one primary action.
- No required field should require more than 2 minutes to fill.
- Show an estimated time: *"Takes about 3 minutes"* at the start.
- Auto-save progress so users can resume if they drop off.

---

## Validation Rules

| Field | Rule |
|-------|------|
| Email | Must be a valid format; university domain preferred |
| Year of study | Must select one of the defined enum values |
| Major | Free text, min 2 characters |
| Graduation date | Must be in the future |

---

## Related Documents
- [[interest_assessment]]
- [[goal_setting_wizard]]
- [[profile_builder]]
- [[user_personas]]
