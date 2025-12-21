# 🔐 Authentication & Onboarding Specifications

## 👷 Assigned Users
* **Lead:** @miltonthefirst
* **Dev:** @okunalucky, @imsrkulkarni(Shrinidhi)

## 📝 Overview
This module handles user registration, login, and the critical "Onboarding" step where we capture user roles (Mentee vs. Mentor) and preferences to facilitate matching.

## ⚙️ Functional Requirements

### 1. Login Page
* **Path:** `/login`
* **UI Elements:**
  * Brand logo at top.
  * Email & Password input fields.
  * "Forgot Password" link.
  * "Don't have an account? Sign up" link.
* **Logic:** Authenticate against Firebase Auth.

### 2. Registration Page (Multi-Step)
* **Path:** `/register`
* **Step 1: Basic Info**
  * Name, Email, Password (with strength indicator).
* **Step 2: Role Selection (Crucial)**
  * Radio toggle: "I am a Mentee" vs. "I am a Mentor".
  * *Note:* This decision determines the user's database role.
* **Step 3: Tech Stack**
  * Multi-select tags (e.g., Angular, React, Node.js).
* **Step 4: Experience (Mentors Only)**
  * Dropdown: Junior (1-2y), Mid (3-5y), Senior (6-9y), Lead (10+y).

### 3. Onboarding Flow
After signup, route user to a specific form based on role:
* **Mentee Onboarding:** Collect "Skills to learn," "Learning goals," and "Preferred timezone".
* **Mentor Onboarding:** Collect "Bio/Philosophy," "Expertise areas," and "Availability".

## ✅ Phase 1 Checklist
- [ ] Setup Firebase Auth instance.
- [ ] Build Login Component with validation.
- [ ] Build Register Component (handling the Role Toggle).
- [ ] Create Firestore User collection to store extra profile data.