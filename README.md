# leonis.study

AI-powered study platform that syncs with your school's Canvas LMS, pulls in all your course materials, and generates study guides, quizzes, flashcards, and slides using AI.

[![Live Site](https://img.shields.io/badge/leonis.study-Live-1f6feb?style=flat&logo=googlechrome&logoColor=white)](https://leonis.study)

> This is a showcase repo. The source code is private.

---

## What It Does

- **Canvas LMS sync** — connect your school account and pull in all course content automatically
- **AI study material generation** — generate study guides, practice quizzes, flashcards, and presentation slides from your actual course content
- **AI tutor** — chat with an AI that has full context of your course materials
- **Multi-course support** — manage and generate materials across all your classes
- **Subscription tiers** — free, scholar, and valedictorian plans with Stripe billing

---

## Screenshots

### Landing Page
<img src="images/leonis-landing.png" width="100%" />

### Dashboard
<img src="images/leonis-dashboard.png" width="100%" />

### Study Guide with AI Tutor
<img src="images/leonis-study-guide.png" width="100%" />

---

## Stack

| Layer | Tech |
|-------|------|
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Backend | Supabase Edge Functions (Deno) |
| Sync Worker | Google Cloud Run (Node.js) |
| Database | Supabase Postgres |
| AI | Google Gemini 2.0 Flash |
| Payments | Stripe |
| Hosting | Firebase Hosting |
| Auth | Supabase Auth |

---

**Built by [Sebastian Leon](https://github.com/SebastianLeonD)**
