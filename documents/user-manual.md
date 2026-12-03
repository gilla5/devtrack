---
marp: true
theme: default
paginate: true
---

# DevTrack User Manual

Organize job applications, track progress, and keep follow-ups visible.

**Audience:** Job seekers using the DevTrack web application

---

## Getting started

### Run DevTrack locally

1. Install Python and create a virtual environment.
2. From the project directory, install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Optionally create a `.env` file containing a `SECRET_KEY` and `DATABASE_URL`.
4. Start the development server:

   ```bash
   flask --app run.py run --debug
   ```

5. Open <http://127.0.0.1:5000> and select **Sign up**.

The app creates database tables when it starts. By default, it uses SQLite in the `instance` directory.

---

## Create an account and sign in

- Choose **Sign up** and enter a valid email address, a password of at least 8 characters, and the matching confirmation.
- Email addresses are normalized to lowercase. An email already registered cannot be reused.
- Choose **Log in** and enter the registered email and password.
- Choose **Log out** in the navigation to end your session.
- The dashboard and application pages require you to be signed in.

If sign-in fails, check the email and password and try again. The app does not provide a password-reset flow.

---

## Add and maintain applications

From the dashboard or the Applications page, choose **Add application**. Company and role are required; the other fields are optional.

| Field | What to enter |
|---|---|
| Status | Wishlist, Applied, Interviewing, Offer, or Rejected |
| Date applied | The date you applied |
| Salary min / max | Optional non-negative whole-dollar amounts; maximum cannot be below minimum |
| Job posting URL | A valid URL |
| Next follow-up | The date you plan to follow up |
| Notes | Free-form notes, up to 5,000 characters |

Choose **Save** to create the record. Use **Edit** beside a record to update it. **Delete** removes it after a confirmation prompt; deletion cannot be undone in the app.

---

## Find and export applications

On the Applications page:

- Search by company name using the search box.
- Filter by one status or select **All statuses**.
- Sort by newest date applied, oldest date applied, or company name.
- Browse results 10 at a time with **Previous** and **Next**.
- Choose **Export CSV** to download the matching results.

The CSV uses the current search and status filter and includes all matching records (not just the visible page). Its columns include company, role, status, dates, salary range, job URL, and notes. Spreadsheet-formula-like values are escaped in the export.

---

## Use the dashboard

The dashboard summarizes your records and groups them into a pipeline by status. Select a pipeline card to edit its application.

- **Total applications** counts all your records.
- **Applied** excludes Wishlist records.
- **Interviews** includes Interviewing and Offer records.
- **Applied → interview** is interviews divided by applied.
- **Interview → offer** is offers divided by interviews.
- Rates show 0% when the denominator is zero.

**Follow-ups due this week** lists records due by seven days from today, including overdue items. Offer and Rejected records are excluded.

---

## Privacy and troubleshooting

- Each account sees and exports only its own application records.
- A record belonging to another user is unavailable, including through a guessed record URL.
- Use a private, non-shared account and avoid putting sensitive information in notes.
- If an application is missing, clear the company search and status filter, then check other pages.
- If the app fails to start, confirm the virtual environment is active and dependencies are installed.
- For local test verification, run `pytest` from the project directory.

---

# End

See the project README for setup details and the source repository for implementation and test information.
