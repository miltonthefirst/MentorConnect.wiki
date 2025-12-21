# 🔍 Mentor Directory & Discovery Specifications

## 👷 Assigned Users
* **Lead:** @miltonthefirst
* **Dev:** @Kefilwestill , @meltingwax-19(Gad)

## 📝 Overview
A browsable list of mentors allowing mentees to filter by skill and send connection requests.

## ⚙️ Functional Requirements

### 1. Search & Filter Sidebar
* **Search Bar:** Filter by name or keyword.
* **Filter Options:**
  * **Tech Stack:** Checkboxes (React, Angular, Python, etc.).
  * **Experience Level:** Junior-friendly, Mid-level, Senior.
  * **Availability:** Available this week, Flexible.

### 2. Mentor Cards (Grid View)
Each card must display:
* **Visuals:** Professional Avatar (Circle).
* **Identity:** Name and Job Title (e.g., "Senior Dev @ Google").
* **Tags:** 3-5 Expertise Badges.
* **Rating:** Star icon + numeric rating (e.g., ⭐ 5.0).
* **Action:** "View Profile" button.

### 3. Request Logic
* **Profile View:** Clicking a card opens the detailed profile.
* **Request Form:** Mentees click "Request Mentorship" and fill out:
  * Introduction message.
  * Goals & Expectations.
  * Availability preferences.

## ✅ Phase 1 Checklist
- [ ] Build `MentorListComponent` with Grid layout.
- [ ] Create Filter logic (pipe or service).
- [ ] Build `MentorProfileComponent` (Detailed view).
- [ ] Implement "Request" function (creates a record in `Requests` collection).