# 🏠 User Dashboard Specifications

## 👷 Assigned Users
* **Lead:** @miltonthefirst
* **Dev:** @Shantel300, @Kim-07-sags(Tinevimbo)

## 📝 Overview
The dashboard is the central hub. It changes slightly based on if the user is a Mentee or a Mentor, but the layout remains consistent.

## ⚙️ Functional Requirements

### 1. Layout Structure
* **Left Sidebar:** Navigation links (Dashboard, Inbox, Lessons, Tasks).
* **Right Sidebar:** User profile summary, Progress Stats widget, Upcoming Sessions.

### 2. Main Content Widgets
* **Welcome Banner:** "Welcome back, [Name]!".
* **Quick Stats Row:**
  * Count of Upcoming Sessions.
  * Count of Pending Requests.
  * Count of Active Connections.
* **"Continue Learning" Card (Mentee View):**
  * Shows the next item in their roadmap/course.
  * Includes a visual progress bar.
* **Mentor Connection Tile:**
  * Displays current Mentor/Mentee avatar and name.
  * CTA Button: "Schedule Next Meeting".

## ✅ Phase 1 Checklist
- [ ] Create `MainLayoutComponent` (Sidebar + Header).
- [ ] Build `MenteeDashboardComponent` with widgets.
- [ ] Build `MentorDashboardComponent` with widgets.
- [ ] Implement "Quick Stats" logic to count items from Firestore.