# Welcome to MentorConnect Development Wiki 🚀

> **Tagline:** Find a mentor. Grow together.

## 📋 Project Overview
MentorConnect is a comprehensive platform connecting mentors and mentees for structured learning, guidance, and skill development. Our goal for **Phase 1** is to build a functional MVP that handles user accounts, matching, and basic progress tracking.

---

## 🎯 Phase 1: MVP Feature Scope
We are currently focusing on these four core modules:

### 1. 🔐 Authentication & Onboarding
* **Login/Register:** Email & Password auth with role selection (Mentee vs. Mentor).
* **Onboarding:** Collecting skills, goals, and availability during signup.
* **Status:** `ToDo`

### 2. 🏠 User Dashboards (The Hub)
* **Mentee View:** Progress tracking, upcoming sessions, and mentor status.
* **Mentor View:** Manage pending requests and active mentee lists.
* **Status:** `ToDo`

### 3. 🔍 Mentorship Discovery
* **Directory:** Searchable grid of mentors with filters (Tech stack, Experience).
* **Profiles:** Detailed mentor profiles with bio, skills, and reviews.
* **Status:** `ToDo`

### 4. 📈 Learning & Progress
* **Roadmaps:** Task lists grouped by learning phases.
* **Tracking:** Progress bars and task completion logging.
* **Status:** `ToDo`

---

## 🛠️ Tech Stack & Architecture
* **Frontend:** Angular (Standalone Components)
* **Styling:** Tailwind CSS (Utility-first)
* **Backend:** Firebase (Auth, Firestore, Storage)
* **Routing:** Angular Router

---

## ⚡ Getting Started
Follow these steps to set up your local environment:

```bash
# 1. Clone the repository
git clone git@github.com:miltonthefirst/MentorConnect.git

# 2. Install dependencies
npm install

# 3. Start the development server
ng serve