# FACELOG

**Facial-recognition attendance system: register students with a webcam photo, then mark attendance automatically when their face is recognised.**

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-backend-000000?logo=flask&logoColor=white)
![DeepFace](https://img.shields.io/badge/DeepFace-VGG--Face-FF6F00)
![OpenCV](https://img.shields.io/badge/OpenCV-image%20processing-5C3EE8?logo=opencv&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-database-003B57?logo=sqlite&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white)

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Tech stack](#tech-stack)
- [How it works](#how-it-works)
- [Privacy and consent](#privacy-and-consent)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [API reference](#api-reference)
- [Project structure](#project-structure)
- [Deployment](#deployment)
- [Known limitations](#known-limitations)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## Overview

FACELOG replaces paper sign-in sheets with face recognition. An administrator registers each student once with a photo taken from the webcam. After that, the live scanner captures frames from the camera, compares them against the registered faces for the selected class, and records attendance for whoever it recognises.

The repository contains two parts that run side by side:

- **Backend** (`app.py`): a Flask API that does face detection and verification with DeepFace and stores students, classes, attendance and an audit log in SQLite.
- **Frontend** (`src/`): a Vite + React + TypeScript single-page app with a student registration form and a live webcam scanner.

## Features

- **Student registration with face check**: rejects photos with no face or more than one face before saving.
- **Automatic attendance**: webcam frames are verified against each registered student in the chosen class using DeepFace's VGG-Face model; a match writes an attendance record.
- **Manual attendance**: mark a student present by ID when recognition is not possible.
- **Classes / sections**: students and attendance are grouped by class; a `Default` class is created automatically.
- **Bulk registration**: add many student records at once from JSON (for example, parsed from a CSV).
- **Search and listing**: filter students by class and search by name or ID.
- **Reports**: daily attendance, date-range summaries with attendance percentage, and a dashboard endpoint (totals, present/absent today, daily counts, top attendees).
- **Exports**: download attendance as CSV or a formatted PDF report (ReportLab).
- **Audit log**: registrations, attendance marks, exports, class creation and logins are logged.
- **Offline demo mode**: if the backend is not reachable, the frontend's Live Demo section says so and runs as a visual demo.

## Tech stack

| Layer | Technology |
| --- | --- |
| Face detection and verification | [DeepFace](https://github.com/serengil/deepface) (VGG-Face model, OpenCV detector) |
| Image handling | OpenCV, NumPy |
| API | Flask, Flask-CORS |
| Storage | SQLite (`attendance.db`), local image folder (`student_faces/`) |
| PDF export | ReportLab |
| Frontend | React 18, TypeScript, Vite 5 |
| UI | Tailwind CSS, shadcn/ui (Radix UI), Framer Motion, lucide-react |

## How it works

```
 Browser (Vite dev server, port 8080)                Flask API (port 5000)
 ┌──────────────────────────────┐   JSON + base64   ┌──────────────────────────────┐
 │ Register New Student         │ ───────────────▶  │ POST /api/register           │
 │  webcam snapshot + details   │                   │  DeepFace.extract_faces      │
 │                              │                   │  save student_faces/<id>.jpg │
 │ Live Demo scanner            │ ───────────────▶  │ POST /api/recognize          │
 │  captures a frame each cycle │                   │  DeepFace.verify vs. class   │
 │                              │ ◀───────────────  │  insert into attendance      │
 └──────────────────────────────┘    JSON result    └──────────────┬───────────────┘
                                                                   │
                                                     attendance.db (SQLite)
```

1. **Registration**: the frontend captures a webcam frame, encodes it as a base64 data URL and posts it with the student's name, ID, optional email and class. The backend checks there is exactly one face, saves the image as `student_faces/<student_id>.jpg` and inserts the student into SQLite.
2. **Recognition**: while scanning, the frontend sends a frame roughly every 1.5 seconds with the selected class. The backend runs `DeepFace.verify` against each student registered in that class, stops at the first match, records attendance (`marked_by = 'auto'`) and returns the student's name, ID and a confidence score (`1 - distance`).
3. **Reporting**: the remaining endpoints read the same database to list, summarise and export attendance.

The frontend finds the backend through `VITE_API_URL` (default `http://localhost:5000`, see `src/lib/api.ts`). Flask-CORS is enabled for all origins, so the two can run on different ports.

## Privacy and consent

Face images are biometric personal data. Before you use FACELOG with real people:

- **Get consent before enrolling anyone's face.** Tell people what is stored, where, for how long, and who can see it, and follow the data-protection rules that apply where you are.
- **Don't commit face images or the database.** `student_faces/` and `attendance.db` are git-ignored for this reason. Keep them out of forks, pull requests, issues and screenshots.
- Use test photos of yourself (or people who have agreed) when developing.
- Deleting a student through the API also removes their stored image and attendance records.

## Prerequisites

- **Python 3** with `pip`. The repository does not pin a version; use one supported by TensorFlow (which DeepFace installs), such as Python 3.10–3.12.
- **Node.js** (18 or newer is a safe choice for Vite 5) and **npm**. A `bun.lockb` is also present if you prefer Bun.
- **A webcam** and a modern browser. Browsers only allow camera access on `localhost` or over HTTPS.
- **Disk space and internet on first run**: DeepFace downloads the VGG-Face model weights the first time it verifies a face.

## Installation

```bash
# 1. Clone
git clone https://github.com/The-Geek-dev/facelog.git
cd facelog

# 2. Backend (Python)
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install flask flask-cors deepface opencv-python numpy reportlab
# If DeepFace reports that tf-keras is missing (newer TensorFlow versions), also run:
# pip install tf-keras

# 3. Frontend (Node)
npm install

# 4. Optional: point the frontend at a different backend URL
cp .env.example .env
```

There is no `requirements.txt` yet; the Python packages above are the ones `app.py` imports.

## Configuration

The backend reads no environment variables of its own. It uses fixed values in `app.py`: port `5000`, debug mode on, the database file `attendance.db` and the image folder `student_faces/`, both relative to the folder you start it from. Both are created automatically on first run.

Frontend variables (Vite only exposes variables prefixed with `VITE_`):

| Name | Required | What it does | Default |
| --- | --- | --- | --- |
| `VITE_API_URL` | No | Base URL of the Flask backend used by `src/lib/api.ts` | `http://localhost:5000` |

**Admin login:** `POST /api/auth/login` compares the submitted password against a hash of a default password that is hard-coded in `app.py`. Change it before running FACELOG anywhere other than your own machine.

## Usage

Run the backend and frontend in two terminals, both from the repository root.

```bash
# Terminal 1: Flask API on http://localhost:5000
python app.py
```

```bash
# Terminal 2: Vite dev server on http://localhost:8080
npm run dev
```

Then open <http://localhost:8080>:

1. Scroll to **Register New Student**, allow camera access, capture a photo and fill in the details.
2. Scroll to **Live Demo**, pick the same class and start the camera to begin scanning. Recognised students appear in the attendance log, which can be downloaded as CSV.

### npm scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the Vite dev server (port 8080) |
| `npm run build` | Production build into `dist/` |
| `npm run build:dev` | Build in development mode |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |

### Example requests

```bash
# List classes (also used by the frontend as a health check)
curl http://localhost:5000/api/classes

# Create a class
curl -X POST http://localhost:5000/api/classes \
  -H "Content-Type: application/json" \
  -d '{"class_name": "CSC101", "description": "Intro to Computing"}'

# Mark a student present manually
curl -X POST http://localhost:5000/api/attendance/manual \
  -H "Content-Type: application/json" \
  -d '{"student_id": "STU001", "class_section": "CSC101"}'

# Download a PDF report for a date range
curl -o report.pdf "http://localhost:5000/api/export/pdf?start_date=2026-01-01&end_date=2026-01-31&class_section=CSC101"
```

## API reference

All routes are served by `app.py` under `http://localhost:5000`. Request bodies are JSON. Images are sent as data URLs (`data:image/jpeg;base64,...`); the backend uses the part after the comma.

| Method | Route | Purpose | Input |
| --- | --- | --- | --- |
| `POST` | `/api/auth/login` | Check the admin password | body: `password` |
| `POST` | `/api/register` | Register one student with a face photo | body: `name`, `student_id`, `image`, optional `email`, `class_section` |
| `POST` | `/api/register/bulk` | Register many students without photos | body: `students` (list of `name`, `student_id`, optional `email`, `class_section`) |
| `POST` | `/api/recognize` | Recognise a face and mark attendance | body: `image`, optional `class_section` (default `Default`) |
| `POST` | `/api/attendance/manual` | Mark attendance by student ID | body: `student_id`, optional `class_section` |
| `GET` | `/api/students` | List students | query: optional `class_section`, `search` |
| `DELETE` | `/api/students/<student_id>` | Delete a student, their image and attendance | path: `student_id` |
| `GET` | `/api/attendance` | Attendance for one day | query: optional `date` (`YYYY-MM-DD`, default today), `class_section` |
| `GET` | `/api/attendance/range` | Days present and percentage per student | query: `start_date`, `end_date`, optional `class_section` |
| `GET` | `/api/analytics/dashboard` | Totals, today's present/absent, daily counts, top 5 attendees | query: optional `days` (default 7), `class_section` |
| `GET` | `/api/export/csv` | Attendance records as a CSV download | query: `start_date`, `end_date`, optional `class_section` |
| `GET` | `/api/export/pdf` | Attendance summary as a PDF download | query: `start_date`, `end_date`, optional `class_section` (default `All`) |
| `GET` | `/api/classes` | List classes | none |
| `POST` | `/api/classes` | Create a class | body: `class_name`, optional `description` |
| `GET` | `/api/audit-logs` | Recent audit log entries | query: optional `limit` (default 50) |

Successful recognition returns:

```json
{ "recognized": [ { "student_id": "STU001", "name": "Jane Doe", "confidence": 0.71 } ] }
```

Errors return `{ "error": "..." }` with status `400`, `404` or `500`.

The current frontend calls `/api/register`, `/api/recognize` and `/api/classes`. `src/lib/api.ts` also has helpers for the students, attendance and manual-attendance endpoints; the remaining routes are available for your own dashboards or scripts.

## Project structure

```
facelog/
├── app.py                  # Flask API: face detection/verification, SQLite, exports
├── student_faces/          # Registered face images (git-ignored; see its README)
├── attendance.db           # SQLite database, created on first run (git-ignored)
├── index.html              # Vite HTML entry
├── public/                 # Static assets (favicon, robots.txt)
├── src/
│   ├── main.tsx            # React entry point
│   ├── App.tsx             # Page layout: hero, features, registration, live demo, contact
│   ├── components/         # Section components, incl. "Student Registration.tsx" and LiveDemo.tsx
│   │   └── ui/             # shadcn/ui primitives
│   ├── hooks/              # React hooks
│   ├── lib/
│   │   ├── api.ts          # Backend URL and API client
│   │   └── utils.ts
│   ├── pages/              # Page components
│   └── assets/             # Images used by the landing sections
├── package.json            # Frontend scripts and dependencies
├── vite.config.ts          # Dev server (port 8080) and "@" alias
├── tailwind.config.ts
└── tsconfig*.json
```

## Deployment

The repository has no deployment configuration (no Dockerfile, Procfile or hosting config). To run it beyond your own machine you would need to:

- build the frontend with `npm run build` and serve `dist/` from any static host, setting `VITE_API_URL` at build time to your backend's URL;
- run `app.py` behind a production WSGI server instead of Flask's debug server, on a host that can run TensorFlow and keep `attendance.db` and `student_faces/` on persistent storage;
- serve the frontend over HTTPS so browsers allow webcam access;
- replace the hard-coded admin password and add real authentication (see limitations).

## Known limitations

- **Security**: the API has no authentication on its routes; the login endpoint only checks a hard-coded default password and issues no session or token. CORS is open to all origins and Flask runs in debug mode. Do not expose it to the internet as is.
- **Scaling**: recognition calls `DeepFace.verify` once per registered student in the class, so it slows down as a class grows.
- **First match wins**: the loop stops at the first student DeepFace verifies; it does not look for the closest match.
- **Repeat records**: every successful recognition inserts a new attendance row; summaries count distinct days, but the raw log can contain several entries per student per day.
- **Bulk-registered students have no photo** and cannot be recognised until an image is linked to them.
- **One student per request**: registration rejects photos with more than one face, and recognition returns at most one student per frame.
- **Paths are relative**: start `app.py` from the repository root so it uses `attendance.db` and `student_faces/` there.
- **No Python dependency file** and no automated tests yet.
- The project was scaffolded with Lovable; some components and assets (for example `Team.tsx` and `src/pages/Index.tsx`) are template leftovers not used by the app.

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) for the development workflow, and never include real people's face images or database files in a pull request.

## License

No license has been chosen yet. Until one is added, all rights are reserved by the author.

## Author

**Austine Okoye**

- GitHub: [@The-Geek-dev](https://github.com/The-Geek-dev)
- LinkedIn: [austine-okoye](https://linkedin.com/in/austine-okoye/)
- Portfolio: [austine-okoye.vercel.app](https://austine-okoye.vercel.app)
- Fiverr: [austine_okoye](https://www.fiverr.com/austine_okoye)
