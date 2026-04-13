# VITS Academic Management System

VITS Academic Management System (Vignan Institute of Technology and Science) is a full-stack College ERP final-year project built with Django, SQLite, HTML/CSS, and Bootstrap.

## Features

- Role-based login system: Admin, HOD, Faculty, Student
- Dual authentication:
  - Username/password login (all users)
  - Face login (students only)
- Modules with CRUD + pagination:
  - Student Management
  - Faculty Management
  - Attendance System
  - Examination System
  - Fee Management
  - Placement Management
  - Notification System
  - Timetable Module
  - Dashboard
  - Activity Logs
- Dashboard analytics using Chart.js
- Reports:
  - Student CSV export
  - Attendance PDF export
- Notification email alerts (SMTP supported)
- Secure patterns:
  - `login_required` protection
  - CSRF in forms
  - POST-only logout

## Tech Stack

- Backend: Django
- Database: SQLite
- Frontend: HTML, CSS, Bootstrap
- AI Feature: OpenCV + face_recognition

## Installation

```bash
pip install -r requirements.txt
```

## Run

```bash
python manage.py migrate
python manage.py runserver
```

## Email Alert Setup (Required for Real Inbox Delivery)

Low-attendance alerts currently use each student's `email` as the parent/guardian email.

Set environment variables in PowerShell before running the server:

```powershell
$env:EMAIL_BACKEND="django.core.mail.backends.smtp.EmailBackend"
$env:EMAIL_HOST="smtp.gmail.com"
$env:EMAIL_PORT="587"
$env:EMAIL_USE_TLS="true"
$env:EMAIL_HOST_USER="your_email@gmail.com"
$env:EMAIL_HOST_PASSWORD="your_app_password"
$env:DEFAULT_FROM_EMAIL="your_email@gmail.com"
```

Then run:

```bash
python manage.py runserver
```

Notes:
- For Gmail, use an App Password (not your normal account password).
- Without valid SMTP credentials, Django cannot deliver real emails.

## Face Login Setup Notes

1. Create users and assign roles in Django admin.
2. For student face login, create Student records and link each student to a Django user.
3. Login as Admin/HOD/Student and open Face Register.
4. Enter roll number and capture samples from webcam.
5. Use Login with Face on the login page.

## Campus Background Image

Add VITS campus image to:

`static/images/vits-campus.jpg`

This image is used as full-screen login background with dark blue gradient overlay and right-aligned glassmorphism login panel.

## Default Important Routes

- `/login/`
- `/face-login/`
- `/dashboard/`
- `/face-register/`
- `/module/students/`
- `/module/faculty/`
- `/module/attendance/`
- `/module/exams/`
- `/module/fees/`
- `/module/placements/`
- `/module/notifications/`
- `/module/timetable/`
- `/module/activity-logs/`

## Notes

- Face recognition depends on local webcam availability.
- In low-light conditions, face capture quality may drop.
- For production deployment, use PostgreSQL and proper media/static hosting.
