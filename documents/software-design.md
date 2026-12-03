---
marp: true
theme: default
paginate: true
---

# DevTrack Software Design

**Design notes** · feature responsibilities, data rules, and user-facing behavior

---

## Design goals

- Keep the core workflow simple: record an application, update its status, and revisit follow-ups.
- Keep each user's data private by applying ownership scoping at the query layer.
- Prefer server-rendered pages and standard HTML forms over a separate frontend/API stack.
- Centralize shared database, login, and CSRF extensions and reuse form validation.
- Make the current implementation easy to run locally and test with pytest.

---

## Module responsibilities

| Module | Design responsibility |
|---|---|
| `app/__init__.py` | App factory, configuration, extension initialization, model loader, blueprint registration, table creation |
| `app/extensions.py` | Shared SQLAlchemy, Flask-Login, and CSRF extension instances |
| `app/models.py` | User and Application persistence models, password helpers, allowed statuses |
| `app/forms.py` | Registration, login, and application input definitions and validation |
| `app/auth/routes.py` | Account creation, login, logout, duplicate-email handling |
| `app/applications/routes.py` | Ownership-checked CRUD, list filtering/pagination, CSV export |
| `app/dashboard/routes.py` | User-specific pipeline, metrics, and upcoming follow-ups |
| `app/templates/` | Jinja page rendering, shared layout, and feature pages |

---

## Core domain rules

### User

- Email is required, at most 255 characters, unique, and stored lowercase after trimming.
- Password length on registration is 8–128 characters; only its generated hash is persisted.
- A user has many applications; deleting the user cascades through the ORM relationship.

### Application

- Each record belongs to exactly one user.
- Company and role are required, each at most 120 characters.
- Status is selected from Wishlist, Applied, Interviewing, Offer, and Rejected.
- Applied date, salary bounds, job URL, notes, and follow-up date are optional.
- Salary values must be non-negative; maximum salary cannot be lower than minimum.
- Job URL must pass URL validation; notes are limited to 5,000 characters.

---

## Route and interaction design

| Method and route | Behavior |
|---|---|
| `GET, POST /register` | Validate input, reject duplicate email, create user, sign in, redirect to dashboard |
| `GET, POST /login` | Authenticate credentials; redirect only to a same-site relative `next` path |
| `POST /logout` | End the authenticated session |
| `GET /` | Render dashboard metrics, status board, and follow-ups |
| `GET /applications/` | List owned records with search, status filter, sorting, and 10-item pagination |
| `GET /applications/export.csv` | Export all owned rows matching the active company search and status filter |
| `GET, POST /applications/new` | Validate and create an application |
| `GET, POST /applications/<id>/edit` | Load only an owned record, validate and save updates |
| `POST /applications/<id>/delete` | Delete only an owned record |

Form routes follow the validate → persist → flash → redirect pattern on success. Invalid forms are re-rendered with validation errors.

---

## Query and metric design

- Every application list, export, and dashboard data query starts with `user_id=current_user.id`.
- Search matches company names case-insensitively; only known status values are applied as filters.
- Sort options are newest date applied, oldest date applied, and company A–Z. Application ID breaks sort ties.
- List pages contain 10 records; CSV export is not limited to the visible page.
- `applied = total - wishlist`; `interviews = interviewing + offers`.
- Interview rate is `interviews / applied`; offer rate is `offers / interviews`; zero denominators yield 0%.
- Follow-ups through today plus seven days are included; Offer and Rejected items are omitted.

---

## Security and failure behavior

- Flask-Login guards dashboard and application endpoints.
- The owner-scoped `get_owned` lookup returns 404 for both missing and another user's record.
- Flask-WTF provides CSRF protection for forms and state-changing POST routes.
- Login errors use a generic message that does not distinguish an unknown email from a wrong password.
- Login continuation accepts only paths starting with one `/`, rejecting protocol-relative `//` destinations.
- CSV cells beginning with formula-like characters are prefixed to reduce spreadsheet formula execution risk.
- Debug secret fallback is for development only; deployments must provide a strong `SECRET_KEY`.

---

## Test strategy and design constraints

The current pytest suite covers account flows, duplicate registrations, invalid credentials, login requirements, application creation, ownership isolation, dashboard metrics, empty-state percentages, and filtered CSV export with formula escaping.

Tests use the Flask test client and in-memory SQLite. Important current constraints:

- `db.create_all()` is used instead of database migrations.
- There is no password reset, email verification, notification delivery, or attachment workflow.
- Application status is constrained through the form choices; the database column itself does not declare an enum/check constraint.
- Production deployment, database backup, and operational monitoring are outside the current codebase.

---

# End

Update this design document when route contracts, validation rules, data relationships, or security behavior change.
