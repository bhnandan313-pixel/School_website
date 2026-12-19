# Northbridge Academy Portal

School management portal (`School_website`) built with React + TypeScript + Firebase: role-based views for dashboard, attendance, marks, faculty console, and profiles, backed by Firestore with security rules.

## âœ¨ Features

- Login + profile views with role handling
- Dashboard, attendance view, and marks view
- Faculty console for staff actions
- Firestore data layer (`src/services/schoolService.ts`) with seed data
- Firestore security rules (`firestore.rules`, `DRAFT_firestore.rules`)

## ðŸ› ï¸ Tech Stack

- React + TypeScript + Vite (dev server on port 3000)
- Firebase (Auth/Firestore) Â· Google Gemini API (optional features)
- Tailwind CSS

## ðŸš€ Setup Guide

### Prerequisites

- Node.js 18+
- A Firebase project (for Auth/Firestore) â€” config lives in `src/firebase.ts` / `firebase-applet-config.json`

### Run locally

```powershell
git clone https://github.com/bhnandan313-pixel/School_website.git
cd School_website
npm install
Copy-Item .env.example .env   # then set GEMINI_API_KEY (and APP_URL if needed) in .env
```

Make sure your Firebase project config is set in `src/firebase.ts` (see `firebase-applet-config.json`), then start the dev server:

```powershell
npm run dev                   # Vite on http://0.0.0.0:3000
```

### Production build

```powershell
npm run build
npm run preview
```

### Deploy Firestore rules

```powershell
# Review security_spec.md, then deploy firestore.rules to your Firebase project
firebase deploy --only firestore:rules
```

## ðŸ“ Project Structure

```
src/
â”œâ”€â”€ App.tsx                  # Portal shell & routing
â”œâ”€â”€ components/              # DashboardView, AttendanceView, MarksView,
â”‚                            # FacultyConsoleView, LoginView, ProfileView
â”œâ”€â”€ services/schoolService.ts# Firestore data service
â”œâ”€â”€ data/seedData.ts         # Seed data
â””â”€â”€ firebase.ts              # Firebase config/init
firestore.rules              # Firestore security rules
firebase-blueprint.json      # Firebase blueprint
```

---

*Made by [Nandan B H](https://github.com/bhnandan313-pixel)*
