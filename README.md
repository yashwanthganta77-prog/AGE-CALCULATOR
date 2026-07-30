# Age Calculator

A beautiful, modern, responsive Age Calculator built with React, TypeScript, Vite, and Tailwind CSS. It features a glassmorphism UI, animated gradient backgrounds, dark/light mode, a live ticking seconds counter, confetti on birthdays, and PDF export.

## Features

- **Exact age** in Years, Months, Weeks, Days, Hours, Minutes, and a live Seconds counter
- **Extra calculations**: next birthday countdown, days remaining, day of birth, birth month, Western & Chinese zodiac, age on Mars, heartbeats, and breaths
- **Fun facts**: days lived, blinks, sleep years, full moons, heartbeats, and breaths
- **Live digital clock** with the current date
- **Dark mode / Light mode** toggle (remembers your choice)
- **Animated buttons**, hover effects, and smooth transitions
- **Loading animation** while calculating
- **Confetti animation** when today is your birthday
- **Copy, Download as PDF, and Share** your results
- **Validation**: future dates blocked, required fields enforced, clear error messages
- Fully **responsive** and mobile-friendly

## Tech Stack

- HTML5 / CSS3 / JavaScript (ES6) via React + TypeScript
- Vite (dev server & build)
- Tailwind CSS (styling & glassmorphism)
- lucide-react (icons)

## Getting Started

```bash
npm install
npm run dev      # start dev server
npm run build    # production build
npm run preview  # preview the build
```

## Project Structure

```
src/
  components/   UI components (Hero, AgeForm, Results, FunFacts, etc.)
  hooks/        useTheme hook (dark/light mode)
  lib/          age.ts — age, zodiac & fun-fact calculations
  App.tsx       main app wiring
  index.css     global styles + glassmorphism
```

## Notes

- All calculations run locally in the browser using your device's clock.
- The PDF download uses the browser's print dialog — choose "Save as PDF".
- No data is sent anywhere; everything stays on your device.

---

Created by Your Name
