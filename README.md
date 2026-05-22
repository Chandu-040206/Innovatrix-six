# BodhaPlay — STEM Education Portal

## Overview

BodhaPlay is a static education portal built for student and teacher experiences. It combines login/register flows, a student dashboard, gamified subject content, NCERT resources, quizzes, teacher tools, and an interactive city-builder game.

## Features

- Student and teacher login workflows
- Student portal landing page with direct navigation to learning sections
- NCERT content library and grade-based resources
- Interactive quiz module
- Subject game hub with multiple categories
- Academic City Builder educational game
- Teacher portal with assignment creation, student doubt management, progress, and resources
- Voice assistant navigation support on student-facing pages
- Mobile-friendly and modern UI with animated visuals

## Available Pages

- `index.html` — login page for students and teachers
- `stu_reg.html` — student registration page
- `tea_reg.html` — teacher registration page
- `bodha_portal.html` — main student portal landing page
- `dashboard.html` — student dashboard overview
- `ncert-content.html` — NCERT learning content library
- `quiz.html` — quiz and practice interface
- `teachers-corner.html` — teacher support and learning corner for students
- `subject-games.html` — subject-wise game selection hub
- `academic-city-builder.html` — interactive city builder game experience
- `results.html` — results and achievement dashboard
- `tea_portal.html` — teacher portal with navigation and tools

## Tech Stack

- HTML5
- CSS3
- JavaScript
- Google Fonts (`Poppins`)
- Browser `localStorage` for simple state persistence

## Folder Structure

This repository is a static site with all files in the project root:

```
/ (project root)
  ├─ academic-city-builder.html
  ├─ bodha_portal.html
  ├─ dashboard.html
  ├─ index.html
  ├─ ncert-content.html
  ├─ quiz.html
  ├─ results.html
  ├─ stu_reg.html
  ├─ subject-games.html
  ├─ tea_portal.html
  ├─ tea_reg.html
  ├─ teachers-corner.html
  └─ README.md
```

## Setup Instructions

### Run locally

1. Clone or download the repository.
2. Open the project folder in your code editor.
3. Open `index.html` directly in a modern browser.

### Optional local server

For the best development experience, run a static server from the project root:

```bash
cd /home/user/CODES/SIH2025
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000/index.html
```

## Environment Variables

- None required.
- This project is fully static and runs entirely in the browser.

## API Endpoints

- None used.
- All functionality is client-side.

## Browser Storage

- The login pages store `username`, `role`, and `points` in browser `localStorage`.
- No external backend or database is required.

## How It Works

- `index.html` supports two tabs: Student Login and Teacher Login.
- Student login redirects to `bodha_portal.html`.
- Teacher login redirects to `tea_portal.html`.
- Registration pages redirect users to the student portal after signup.
- Student pages include voice commands for navigation and a sidebar menu.
- Game and learning pages link between content modules.

## Notes

- The project is designed for easy extension with additional static pages.
- Keep the interface consistent by reusing existing CSS and sidebar/navigation patterns.
- If you add backend support later, document new API routes and environment variables in this README.
