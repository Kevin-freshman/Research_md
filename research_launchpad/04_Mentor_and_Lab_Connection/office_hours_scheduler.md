# Office Hours Scheduler

## Overview

The Office Hours Scheduler is a lightweight calendar integration that allows students to book a time to speak with a mentor — either for a first informational meeting after a request is accepted, or for ongoing check-ins.

---

## Core Functionality

- Mentor sets their available time slots (recurring or one-off)
- Students see available times and book a slot with a single click
- Both parties receive a calendar invite with a video call link (or room location)
- Automated reminders sent 24 hours and 1 hour before

---

## Mentor Setup

Mentors configure availability from their dashboard:

| Setting | Options |
|---|---|
| Availability window | Weekly recurring / specific dates only |
| Session length | 15 min / 30 min / 45 min / 1 hour |
| Max bookings per week | 1–10 slots |
| Meeting format | Virtual (auto-link) / In-person (room) / Student's choice |
| Buffer between slots | 0 / 10 / 15 min |
| Booking lead time | Same day / 24h notice / 48h notice required |

---

## Student Booking Flow

1. After a mentorship request is accepted, student receives a "Schedule your first meeting" prompt on [[activity_dashboard]].
2. Student views available slots on a calendar view.
3. Student selects a slot and adds a brief agenda note (optional, 100 chars max): *"Looking to discuss the immunology project and what skills I'd need."*
4. Booking confirmed — both parties receive confirmation.

---

## Video Call Integration

Supported platforms (mentor selects preference):
- Google Meet (auto-generated link)
- Zoom (requires Zoom account link)
- Microsoft Teams
- Custom link (e.g., lab Zoom room URL)

---

## Cancellation Policy

- Students can cancel up to 2 hours before a meeting.
- Two no-shows by a student within 30 days triggers a warning and temporary booking suspension.
- Mentors can cancel anytime; a reschedule suggestion is auto-sent to the student.

---

## Related Documents
- [[mentorship_request_flow]]
- [[mentor_directory]]
- [[activity_dashboard]]
