
# 🧠 Behavior Change Lifestyle App

> **A lifestyle app that uses behavioral science principles to gradually guide users toward healthier habits in sleep, food, and physical activity through intelligent interventions.**

-----

## 📖 Core Philosophy

**User Review Required:** This is **NOT** a passive tracking tool.

The focus is on **active behavior change** through graduated interventions, nudges, and personalized guidance. We prioritize long-term engagement over short-term intensity.

> **⚠️ IMPORTANT:**
> **The Fogg Behavior Model:** The application logic is strictly based on the formula:
> $$B = M \times A \times P$$
> *(Behavior = Motivation × Ability × Prompt)*

> **📅 WEEKLY STRUCTURE:**
> Success is measured **weekly**, not daily. This reduces pressure and allows for flexibility, preventing the "all-or-nothing" mindset that often leads to user churn.

-----

## 🏗️ Design & Architecture

### Key Design Decisions

  * **Gradual Progression System:** Users move through defined stages (Awareness → Mastery).
  * **Smart Intervention Engine:** Delivers timely nudges to increase motivation or reduce friction.
  * **Personalized Journey:** Every user starts from their own unique baseline.
  * **Weekly Reflection:** Emphasis on retrospective analysis rather than daily data entry fatigue.

### The Progression Model

The app guides users through four distinct stages:

| Stage | Timeline | Focus |
| :--- | :--- | :--- |
| **1. Awareness** | Weeks 1-2 | Understanding current habits; zero pressure to change. |
| **2. Experimentation** | Weeks 3-4 | Trying tiny changes; learning what works. |
| **3. Building** | Weeks 5-8 | Consistent small improvements; building routines. |
| **4. Mastery** | Weeks 9+ | Optimizing and maintaining a healthy lifestyle. |

-----

## 💻 Implementation Details

### 1\. Core Application Structure

The application utilizes a modern, vanilla JavaScript stack optimized for performance and mobile-first usage.

[Image of glassmorphism mobile UI interface]

  * `index.html`: The main entry point. Features a responsive layout with meta tags for SEO and PWA capabilities.
  * `styles.css`: A comprehensive design system featuring:
      * **Glassmorphism:** Premium look with blur effects and gradients.
      * **Dark Mode:** Vibrant gradients on dark backgrounds.
      * **Typography:** Uses the 'Inter' font family.
      * **Animations:** Smooth transitions for a polished feel.
  * `app.js`: Handles the main logic, including the Behavior Change Engine, user progression tracking, and LocalStorage persistence.

### 2\. The Behavior Change Engine (`intervention-engine.js`)

The engine implements the **B = MAP** logic:

  * **Motivation Layer:** Progressive goal difficulty, visual progress indicators, and streak tracking.
  * **Ability Layer:** "Tiny habits" approach (minimal viable actions) and simplified logging (e.g., photo capture for food vs. detailed entry).
  * **Prompt Layer:** Context-aware notifications (e.g., "Ready for bed?" based on user patterns) and "Anchor moments."

### 3\. Data Model

The user state is managed via a robust JSON object structure:

```json
{
  "stage": "awareness", // options: awareness | experimentation | building | mastery
  "pillars": {
    "sleep": { "baseline": 0, "current": 0, "goal": 0, "consistency": 0 },
    "food": { "baseline": 0, "current": 0, "goal": 0, "consistency": 0 },
    "activity": { "baseline": 0, "current": 0, "goal": 0, "consistency": 0 }
  },
  "weeklyGoals": [],
  "interventionHistory": [],
  "preferences": {}
}
```

-----

## 🧩 UI Components (`components.js`)

1.  **Onboarding Flow:** Non-judgmental baseline capture and goal setting.
2.  **Dashboard:** Displays the current stage, today's "Nudge," and weekly progress (hiding daily metrics to reduce anxiety).
3.  **Food Tracking:** Camera integration for image capture with AI calorie estimation (simulated).
4.  **Reflection:** Guided prompts to celebrate wins and plan for the upcoming week.

-----

## ✅ Verification Plan

### Manual Verification

Since this is a new implementation, primary verification is done via User Flow Testing:

  * **Onboarding:** Verify baseline data capture and correct stage assignment.
  * **Interventions:** Ensure the dashboard displays the correct "Nudge" based on the user's specific stage.
  * **Logging:** Test camera inputs (food) and quick-tap inputs (sleep/activity).
  * **Responsiveness:** Test across Mobile (375px), Tablet (768px), and Desktop (1920px).

### Automated Tests (Future Roadmap)

  * **Unit Tests:** For the intervention selection algorithm.
  * **Integration Tests:** For LocalStorage data persistence.
  * **E2E Tests:** For critical flows like "Weekly Reflection."

