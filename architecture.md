---
marp: true
theme: default
paginate: true
---

# DevTrack Architecture

**System overview** · Flask web application for private job-application tracking

---

## System context

```text
                  HTTP / HTML forms
  User's browser <--------------------> Flask application
                                           |
                            +--------------+--------------+
                            |              |              |
                       Auth routes   Applications     Dashboard
                            |              |              |
                            +---------- SQLAlchemy -------+
                                           |
                                  SQLite or PostgreSQL
```

- The browser renders server-generated Jinja templates and submits HTML forms.
- Flask-Login manages authenticated sessions; Flask-WTF protects form submissions with CSRF tokens.
- SQLAlchemy is the persistence interface. SQLite is the local default; `DATABASE_URL` can select PostgreSQL.
- Gunicorn is listed as the production WSGI server; deployment configuration is not included in this repository.

---

## Application composition

`run.py` loads environment variables and creates the Flask app through the application factory.

`create_app` configures the instance path and database URI, applies test overrides, initializes shared extensions, and registers three blueprints:

| Blueprint | Responsibility | Main paths |
|---|---|---|
| `auth` | Registration, login, logout | `/register`, `/login`, `/logout` |
| `applications` | User-owned CRUD, list, filters, CSV export | `/applications/…` |
| `dashboard` | User-specific statistics, pipeline, follow-ups | `/` |

Templates are organized by feature under `app/templates`. Shared page structure and CSS live in `base.html` and `app/static/css/style.css`.

---

## Request and data flow

1. The browser requests a route or submits a form.
2. Flask dispatches to the route registered on the relevant blueprint.
3. Login-required routes use Flask-Login to require an authenticated user.
4. WTForms validates form input; CSRF protection checks submitted tokens.
5. Route logic queries or updates SQLAlchemy models, then renders a template, redirects, or returns a CSV response.
6. SQLAlchemy persists changes to the configured database.

Application queries are scoped to `current_user.id`. Detail operations additionally look up both the application ID and owner ID; a non-owned or nonexistent application returns 404.

---

## Data architecture

```text
User (1) ------------------- (many) Application
 id, email [unique]                  id, user_id [foreign key]
 password_hash                      company, role, status
 created_at                         date_applied, salary range
                                    job_url, notes, next_followup
                                    created_at
```

- `User.email` is unique, required, indexed, and normalized to lowercase during registration.
- Passwords are stored as Werkzeug-generated password hashes, never as the submitted password.
- `Application.user_id` is required and indexed; deleting a user cascades to their applications through the ORM relationship.
- Dates use date columns; optional salary values use integer columns.
- The allowed statuses are defined centrally as Wishlist, Applied, Interviewing, Offer, and Rejected.

---

## Runtime configuration and operations

- `SECRET_KEY` configures Flask session signing; the code has a development-only fallback.
- `DATABASE_URL` overrides the default SQLite database at `instance/devtrack.db`.
- The app creates missing tables using `db.create_all()` during app initialization. Schema changes do not currently use a migration framework.
- Automated tests create an isolated in-memory SQLite database and disable CSRF for test-client form submissions.
- Run locally with `flask --app run.py run --debug`; run the suite with `pytest`.

For deployment, set a strong secret key, configure a production database and WSGI server, and do not use Flask debug mode. Production deployment, backups, migrations, and operational monitoring are not configured by this repository.

---

## Current boundaries

- Server-rendered web UI; there is no separate API or client-side application in the current structure.
- No email notifications, password reset, attachments, or resume management are implemented.
- Dashboard statistics are computed from the current user's application records.
- CSV export is generated on demand and uses the active company search and status filter.
- PostgreSQL is supported through SQLAlchemy configuration, but automated tests currently exercise SQLite.

---

# End

Architecture reflects the current repository implementation; roadmap ideas are intentionally not described as existing components.
