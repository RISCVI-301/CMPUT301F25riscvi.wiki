# Sprint Planning & Weekly Reviews

**TA Mentor:** Imgyeong  
**Cadence:** Weekly sprints anchored on Tuesday lab meetings  
**Location:** Tuesday Lab  
**Project:** Community Event Lottery App (mobile)

---

## Team & Areas of Responsibility

| Member | Email | Primary Area |
|---|---|---|
| **Muhammad Zain Asad** | masad4@ualberta.ca | Entrant |
| **Muhammad Salaar Butt** | msbutt1@ualberta.ca | Entrant |
| **Basvi Chunara** | basviyog@ualberta.ca | Organizer |
| **Sanika Verma** | sanika3@ualberta.ca | Organizer |
| **Affan Nazir** | mnazir1@ualberta.ca | Admin |
| **Swayam Sagar** | swayam2@ualberta.ca | Admin |

---

## 7 October 2025 — Sprint 0 (Inception / Part 2 Kickoff)

**Attendance:** All present (Basvi, Zain, Affan, Salaar, Sanika, Swayam)  
**TA:** Imgyeong

### Sprint Review (last week)
- Team–TA introductions; project procedures & expectations reviewed.
- Clarified Part 2 scope and deliverables.
- Began **UI mockups & storyboard sequences** and **initial OO analysis (CRC cards)**.

### Sprint Planning (next week: Oct 7 → Oct 14)
- **Backlog & Estimation:** Form product backlog from provided user stories; add story points & risk (L/M/H).
- **UI/Storyboard:** First pass for main flows (scan QR → event details → join waitlist; organizer create event).
- **CRC Cards:** Identify core classes (Event, EntrantProfile, OrganizerProfile, WaitingList, Lottery, Notification, AdminOps).
- **Tools:** Set up shared Figma; initialize GitHub repo, issues, labels, and project board.

### TA Feedback
- Keep diagrams legible and **embedded** in wiki (no external links).
- Look ahead to Part 3 to avoid rework.

---

## 14 October 2025 — Sprint 0 Review & Part 2 Wrap-Up

**Attendance:** All present  
**TA:** Imgyeong

### Sprint Review (Oct 7 → Oct 14)
- Presented **UI mockups** and **CRC cards**; received feedback.
- Completed **Product Backlog** (IDs, points, risk) and **Storyboard Sequences** in Figma.
- Embedded diagrams in the wiki.

### Sprint Planning (next week: Oct 14 → Oct 21)
- Address TA feedback on UI/CRC.
- Decide **Part 3 (halfway checkpoint)** user stories.
- Prep codebase: folders, coding conventions, minimal CI.

### TA Feedback
- Map mockups to requirement IDs in captions.
- Clarify release plan for the halfway checkpoint.

---

## 21 October 2025 — Sprint 1 Planning (MVP Foundations)

**Attendance:** All present  
**TA:** Imgyeong

### Sprint Review (Oct 14 → Oct 21)
- Addressed UI/CRC feedback.
- Confirmed Part 3 expectations (prototype + server connectivity).

### Sprint Planning (next week: Oct 21 → Oct 28)
**Goal:** MVP foundations across Entrant, Organizer, Admin.

- **Entrant (Zain & Salaar)**
  - **US 01.02.01** — Provide personal info (profile).
  - **US 01.01.03** — View list of joinable events.
  - **US 01.01.01** — Join waiting list.
- **Organizer (Basvi & Sanika)**
  - **US 02.01.01** — Create event *(QR code deferred)*.
  - **US 02.01.04** — Set registration period.
  - **US 02.02.01** — View entrants on waiting list.
- **Admin (Affan & Swayam)**
  - **US 03.04.01** — Browse events.
  - **US 03.05.01** — Browse profiles.

**Engineering Notes:**  
Initialize Firebase collections (events, profiles, waitingLists); scaffold navigation; seed demo data.

---

## 28 October 2025 — Sprint 1 Review & Sprint 2 Planning (Lottery & Admin Ops)

**Attendance:** All present  
**TA:** Imgyeong

### Sprint Review (Oct 21 → Oct 28)
**Completed (demoed):**
- **Entrant:** US 01.02.01, US 01.01.03, US 01.01.01  
- **Organizer:** US 02.01.01 (w/o QR), US 02.01.04, US 02.02.01  
- **Admin:** US 03.04.01, US 03.05.01

Notes: Firebase integration live; basic navigation stable.

### Sprint Planning (next week: Oct 28 → Nov 4)
**Workstream A — Lottery flow & selections**
- **Entrant (Zain & Salaar)**
  - **US 01.04.01** — Receive notification when chosen (“win”).
  - **US 01.05.02** — Accept invitation.
  - **US 01.05.03** — Decline invitation.
  - **US 01.05.04** — See total entrants on a waiting list.
- **Organizer (Basvi & Sanika)**
  - **US 02.05.02** — Set sample size for lottery.
  - **US 02.05.01** — Send “you won” notifications.
  - **US 02.06.01** — View list of chosen entrants.
- **Admin (Affan & Swayam)**
  - **US 03.01.01** — Remove events.

**Workstream B — QR & finalization + admin moderation**
- **Organizer (Basvi & Sanika)**
  - **US 02.01.01** — *QR code sub-task* (generate QR linking to event details/waitlist).
  - **US 02.06.03** — View final list of enrolled entrants.
- **Admin (Affan & Swayam)**
  - **US 03.02.01** — Remove profiles.
  - **US 03.03.01** — Remove images.
  - **US 03.06.01** — Browse uploaded images (for moderation).
  - **US 03.07.01** — Remove organizers that violate policy.

**Notes:**  
Add simple audit log for notifications (foundation for **US 03.08.01**). Optional geolocation flag on join.

---

## 4 November 2025 — Sprint 2 Review & Pre-Demo Polish

**Attendance:** All present  
**TA:** Imgyeong

### Sprint Review (Oct 28 → Nov 4)
**Demoed working prototype:**
- Lottery selection & sample size control; “you won” notifications.
- Entrant accept/decline; total entrants visible.
- Organizer: chosen list; final enrolled list; **QR deep-link** to event details.
- Admin: remove events/profiles/images; browse images; remove organizers.

**TA Feedback:** Overall great; **reduce font size** for better information density.

### Sprint Planning (next days: Nov 4 → Nov 7)
- Apply UI polish per TA feedback (font sizing/spacing).
- Add unit tests (model/control) + intent tests for completed requirements.
- Add Javadoc for public model APIs; file headers with purpose/outstanding issues.
- Finalize UML class diagram; update wiki mockups/storyboards.
- Prepare demo script for lab section.

**Stretch:** Enhance **US 03.08.01** (admin notification log review) post-demo.

---

## Running List of Completed User Stories (to date)

- **Entrant:** US 01.02.01, US 01.01.03, US 01.01.01, US 01.04.01, US 01.05.02, US 01.05.03, US 01.05.04  
- **Organizer:** US 02.01.01 (+QR), US 02.01.04, US 02.02.01, US 02.05.02, US 02.05.01, US 02.06.01, US 02.06.03  
- **Admin:** US 03.04.01, US 03.05.01, US 03.01.01, US 03.02.01, US 03.03.01, US 03.06.01, US 03.07.01