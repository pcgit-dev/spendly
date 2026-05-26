# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Run the development server
python app.py                  # starts on http://localhost:5001

# Install dependencies (activate venv first)
venv\Scripts\activate
pip install -r requirements.txt

# Run tests
pytest
pytest tests/test_something.py  # single test file
```

## Architecture

**Spendly** is a personal expense tracking web app built with Flask + SQLite. It is structured as a teaching project where students incrementally implement features across numbered steps.

### Key files

- `app.py` — all Flask routes. Routes are defined here and render Jinja2 templates.
- `database/db.py` — **students implement** this in Step 1. Must provide `get_db()` (SQLite connection with row_factory and foreign keys), `init_db()` (CREATE TABLE IF NOT EXISTS), and `seed_db()` (sample data).
- `static/css/style.css` — single stylesheet for the entire app.
- `static/js/main.js` — JavaScript is added here incrementally as features are built.

### Template hierarchy

All pages extend `templates/base.html`, which provides the navbar (Sign in / Get started), footer (with Terms and Privacy links), and includes the shared CSS/JS. The `landing.html` template is the exception — it has its own inline `{% block scripts %}` for the video modal.

### Placeholder routes

Several routes in `app.py` return stub strings (e.g. `"Logout — coming in Step 3"`). These are intentional scaffolding for student implementation steps 3–9.

### App name / branding

The product is called **Spendly**. Currency is INR (₹). The tagline is "Track every rupee. Own your finances."
