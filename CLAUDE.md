# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Spendly** is a personal expense tracker web app built with Flask and SQLite. This is a step-by-step student project — many features are stubs with comments indicating which step implements them.

## Commands

```bash
# Install dependencies (use a virtualenv)
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# Run the development server (port 5001)
python app.py

# Run all tests
pytest

# Run a single test file
pytest tests/test_auth.py

# Run a single test
pytest tests/test_auth.py::test_login_success
```

The SQLite database file (`expense_tracker.db`) is gitignored and created at runtime by `init_db()`.

## Architecture

### Entry point: `app.py`
All Flask routes live here. Routes are organized by feature area — auth (`/register`, `/login`, `/logout`), user (`/profile`), and expenses (`/expenses/add`, `/expenses/<id>/edit`, `/expenses/<id>/delete`). Several routes are stubs returning plain strings, to be implemented in later steps.

### Database: `database/db.py`
Must export three functions (not yet implemented — Step 1):
- `get_db()` — returns a SQLite connection with `row_factory = sqlite3.Row` and `PRAGMA foreign_keys = ON`
- `init_db()` — creates all tables using `CREATE TABLE IF NOT EXISTS`
- `seed_db()` — inserts sample data for development

The DB file path (`expense_tracker.db`) sits at the project root.

### Templates: `templates/`
Jinja2 templates. `base.html` is the shared layout — it defines the navbar, footer, and `{% block content %}`. All page templates extend it. The `{% if error %}` pattern is used in auth forms to surface server-side validation errors.

### Static assets: `static/`
- `static/css/style.css` — all styles (no framework; custom CSS)
- `static/js/main.js` — minimal; students add JS here as features are built

## Step-by-step build order

The project is structured in numbered steps (referenced in stub comments):
1. Database setup (`database/db.py`)
2–3. Auth — register, login, logout (passwords hashed via `werkzeug.security`)
4. Profile page
5–6. Expense listing / dashboard
7. Add expense form
8. Edit expense
9. Delete expense

## Key conventions

- Currency is Indian Rupees (₹); format amounts accordingly.
- Forms POST to their own URL (e.g. `<form method="POST" action="/register">`); the same route handles both GET (render form) and POST (process).
- Pass `error=` to `render_template` for inline form errors instead of redirecting.
- Session management will use Flask's built-in `session` (secret key needed in `app.config`).
