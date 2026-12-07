# Employee Login and User Management

## Roles

The application has two login roles: **Admin** and **Employee**. Mentor accounts and mentor dashboards are not part of the active application.

## Login

Sign in with the username or email address and password created by the administrator. Employee accounts are linked to an employee profile.

## Admin user management

After logging in as an admin, open **Users** in the navigation or visit `/admin/users`. Admins can create and edit accounts, link an account to an employee profile, set a new password, and delete other accounts. An admin cannot delete the account currently in use.

## Password storage

Passwords are stored as PBKDF2-SHA256 hashes in `users.json`, not as plain text.

## Data files

- `employees.json` stores employee profiles.
- `tasks.json` stores task assignments and progress.
- `users.json` stores Admin and Employee login accounts.
- `notifications.json` stores application notifications.

The original internship tracker, mentor records, and SQLite prototype are kept in `legacy/` for reference. The Flask application starts from `app.py` and does not use the old CLI tracker or SQLite database.
