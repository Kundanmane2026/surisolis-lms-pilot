# Surisolis Learning: hospital staff pilot

**Live demo:** https://kundanmane2026.github.io/surisolis-lms-pilot/

A pilot learning management system (LMS) that teaches hospital staff patient privacy under India's **Digital Personal Data Protection (DPDP) Act, 2023** and everyday **cyber safety**. It was built for Surisolis Ventures Pvt. Ltd. to show the concept to management.

> Demo City Hospital and every person named in this course are **fictional**. Do not enter real patient or staff data.

## What a learner gets

| Part | What it does |
|---|---|
| Role picker | "Who is most like you?": clinical, front desk and billing, admin and support, or IT. Examples in the lessons change to match. |
| 4 short lessons (about 42 min) | Patient information and you · Privacy in your daily work · Cyber safety · Spot it, report it. Plain English (about school grade 4 to 5 reading level), stories, "What would you do?" choices, golden rules. |
| Listen | Reads each lesson aloud with the browser's own voice. |
| Practice checks | 2 questions after each lesson, with feedback. |
| Final check | 15 scenario questions, new order every attempt, pass mark 12/15, feedback on every answer. |
| Certificate | Issued after all lessons plus a pass, with name, ID, date and course version. Downloads as a PNG. |
| Ask Surya | A study helper. In this edition it works offline and shows the course passage that answers the question. It blocks phone numbers, Aadhaar-style numbers and patient IDs. |

## For supervisors and seniors

Turn on **Supervisor view** (top bar) to see:

- the **legal layer**: DPDP Act sections, DPDP Rules 2025, CERT-In Directions (28.04.2022) and IT Act provisions behind every plain-language point;
- the **demo dashboard**: 12 fictional staff plus your own progress, with completion by department and the most-missed questions;
- **About this pilot**: a ten-minute demo script, privacy notices, an outline of the data processing agreement with client hospitals, the test report and a production roadmap.

## Privacy in this edition

This GitHub edition is a single web page that runs entirely in your browser. Your name and progress are stored **only in this browser** (localStorage). Nothing is sent to Surisolis or any server. Use "Reset my progress" on the About page to clear it.

A separate Claude-hosted edition of the pilot adds sign-in, a shared dashboard of real learners for course admins, and a tutor whose answers Claude writes.

## Run it yourself

Open `index.html` in any modern browser, or serve the folder:

```
python3 -m http.server 8000
```

## Status

Pilot version 0.3. Content legal-reviewed in plain language. Not legal advice. Before use with a real hospital, confirm its own contacts and policies, and run the comprehension test with real staff.

No open-source licence is granted. Prepared for Surisolis Ventures Pvt. Ltd.
