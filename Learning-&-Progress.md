# 📈 Learning & Progress Tracking Specifications

## 👷 Assigned Users
* **Lead:** @miltonthefirst
* **Dev:** @tinaye3434, @Leehon008, @Dephney

## 📝 Overview
The system that allows mentees to view their roadmap, mark tasks as complete, and visualize their growth.

## ⚙️ Functional Requirements

### 1. Roadmap View
* **Structure:** Tasks should be grouped by "Phase" or "Module".
* **Visuals:** Clean list view. Completed items should be grayed out or checked off.

### 2. Task Interaction
* **Checkbox:** Mentees can mark a task as "Done".
* **Logging:** Mentees can add a quick text reflection or update when finishing a task.
* **Validation:** In the future, Mentors will approve this. For MVP, auto-complete is fine.

### 3. Progress Visualization
* **Progress Bar:** Calculate % of completed tasks vs. total tasks.
* **Display:** Show this bar on the Roadmap page and the Dashboard widget.

## ✅ Phase 1 Checklist
- [ ] Design the Task data model in Firestore.
- [ ] Build `RoadmapComponent` to render the list.
- [ ] Implement "Toggle Complete" function.
- [ ] Build visual Progress Bar component.