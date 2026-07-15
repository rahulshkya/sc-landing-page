# SnapClass Frontend Landing Page

Professional landing page for SnapClass, an AI-powered attendance platform for educational institutions.

This project is a Flask-served static landing page that showcases:
- Product value proposition
- Teacher workflow
- Student workflow
- Feature highlights
- Backend technology stack
- Calls to action for the full AI attendance platform

## Live Product CTA

The landing page buttons point to the active SnapClass app:
- https://snapclass-beducated.streamlit.app/

## Project Highlights

- Modern one-page product landing experience
- Sticky navigation with section anchors
- Hero area with product framing and visual cards
- Feature cards for Face Analysis, Voice ID, and QR Roster
- Teacher journey walkthrough (step-by-step)
- Student journey walkthrough (step-by-step)
- Tech stack section focused on AI and cloud backend
- Responsive layout optimized for mobile and desktop

## Tech Stack

### Frontend
- HTML5
- CSS3
- Google Fonts

### Backend (for serving landing page)
- Python
- Flask

## Requirements

- Python 3.9 or newer
- pip
- Flask (listed in requirements.txt)

## Quick Start

### 1) Clone the repository

```bash
git clone <your-repo-url>
cd snapclass-frontend
```

### 2) Create and activate a virtual environment (recommended)

Windows PowerShell:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3) Install dependencies

```bash
pip install -r requirements.txt
```

### 4) Run the app

```bash
python app.py
```

### 5) Open in browser

```text
http://127.0.0.1:5000/
```

## Project Structure

```text
snapclass-frontend/
├── app.py
├── requirements.txt
├── README.md
├── static/
│   ├── css/
│   │   └── style.css
│   └── img/
│       ├── attendance reports.png
│       ├── capture or upload photos.png
│       ├── create new subjects teachers.png
│       ├── home page.png
│       ├── logo.png
│       ├── manage subjects.png
│       ├── new subjects enroll.png
│       ├── Quick actions teachers.png
│       ├── register or login teacher.png
│       ├── share subjects.png
│       ├── student dashboard.png
│       ├── student login.png
│       ├── student registration.png
│       ├── student subjects.png
│       ├── teacher dashboard.png
│       ├── upload multiple photos.png
│       └── voice attendance.png
└── templates/
    └── index.html
```

## Page Sections Explained

### Navigation
- Sticky top navbar with quick links to sections
- Primary CTA to launch AI attendance app

### Hero
- Brand intro: SnapClass AI Powered Attendance System
- Supporting message and call-to-action
- Floating screenshot cards for visual context

### Features
- AI Face Analysis
- Sequential Voice ID
- QR-Driven Roster

### Teacher Journey
- Secure Login
- Interactive Dashboard
- Course Management
- Face ID Attendance
- Voice Attendance
- Actionable Records / Reports

### Student Journey
- Student Subjects
- Student Registration Dashboard
- Student Dashboard
- Enroll Subjects

### Tech Stack Section
- Streamlit and Flask platform integration
- Face registration pipeline
- Voice embeddings workflow
- Supabase cloud storage and auth support

## Important Screenshots

Below are the key visuals used in the landing page and related product journey.

### Brand and Main Views

#### Logo
![SnapClass Logo](static/img/logo.png)

#### Home Page
![Home Page](static/img/home%20page.png)

#### Student Dashboard
![Student Dashboard](static/img/student%20dashboard.png)

### Teacher Workflow Screens

#### Register or Login Teacher
![Register or Login Teacher](static/img/register%20or%20login%20teacher.png)

#### Teacher Dashboard
![Teacher Dashboard](static/img/teacher%20dashboard.png)

#### Quick Actions (Teachers)
![Quick Actions Teachers](static/img/Quick%20actions%20teachers.png)

#### Capture or Upload Photos
![Capture or Upload Photos](static/img/capture%20or%20upload%20photos.png)

#### Upload Multiple Photos
![Upload Multiple Photos](static/img/upload%20multiple%20photos.png)

#### Voice Attendance
![Voice Attendance](static/img/voice%20attendance.png)

#### Attendance Reports
![Attendance Reports](static/img/attendance%20reports.png)

#### Create New Subjects (Teachers)
![Create New Subjects Teachers](static/img/create%20new%20subjects%20teachers.png)

#### Manage Subjects
![Manage Subjects](static/img/manage%20subjects.png)

#### Share Subjects
![Share Subjects](static/img/share%20subjects.png)

### Student Workflow Screens

#### Student Login
![Student Login](static/img/student%20login.png)

#### Student Registration
![Student Registration](static/img/student%20registration.png)

#### Student Subjects
![Student Subjects](static/img/student%20subjects.png)

#### New Subjects Enroll
![New Subjects Enroll](static/img/new%20subjects%20enroll.png)

## Deployment Notes

This repository is currently set up as a Flask-served landing page.

For production deployment, common options include:
- Render
- Railway
- PythonAnywhere
- VPS with Gunicorn + Nginx

## Current Dependency List

From requirements.txt:
- flask

## License

Add your preferred license here (for example: MIT).

## Author

SnapClass Team
