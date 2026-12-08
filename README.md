# Employee Management System

A Flask web application for managing employees and their work through two roles: **Admin** and **Employee**. It keeps the JSON-backed project data and uploaded files while presenting a direct employee management workflow with no mentor role.

## Roles

### Admin
- Manage employee profiles, departments, and login accounts.
- Assign individual or team projects to active employees across departments.
- Review project progress, employee submissions, and progress reports.

### Employee
- View their profile, assigned projects, deadlines, and progress.
- Update project status and submit files directly to the Admin.
- Receive notifications about assigned work and submissions.

## Run locally

```powershell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000`. The initial admin account is configured in `users.json`; change its password after signing in.

Set `FLASK_SECRET_KEY` to a long, random value before starting the app if you need login sessions to survive restarts. Without it, the app creates a fresh key each run and existing sessions are signed out. Set `FLASK_DEBUG=1` only for local development; debug mode is off by default.

## Data and compatibility

Employee records are stored in `employees.json`. Existing task and account data still uses a few legacy `intern` field names internally for compatibility; the application UI and login roles use **Employee**. Old internship tracker and mentor data files are kept in `legacy/` and are not part of the Admin/Employee workflow.

## Stack

Python, Flask, Jinja, Bootstrap, JSON, and ReportLab.
