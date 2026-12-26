# Spendly (`EXPENSE_TRACER`)

A lightweight personal expense tracker built with **Flask**, **SQLite**, **Jinja2**, and **vanilla HTML/CSS/JS**.

> Built with the help of **Claude Code**.

---

## Features

- **Landing page** with hero preview, feature overview, and demo video modal
- **User authentication** — register, sign in, and sign out with hashed passwords (`werkzeug.security`) and session management
- **Dashboard (`/profile`)**
  - Summary cards: total spent, transaction count, and top spending category
  - Recent transactions table
  - Category breakdown with percentage bars
  - Date-range filtering with presets (*All Time*, *This Month*, *Last 3 Months*, *Last 6 Months*) and custom start/end dates
- **Expense management (CRUD)** — add, edit, and delete expenses across 7 categories (`Food`, `Transport`, `Bills`, `Health`, `Entertainment`, `Shopping`, `Other`)
- **Analytics (`/analytics`)** — placeholder *Coming Soon* page
- **Legal pages** — Terms and Conditions (`/terms`) and Privacy Policy (`/privacy`)
- **Automatic SQLite setup & seeding** — creates tables and seeds sample data on first startup

---

## Tech Stack

- **Backend:** Python 3.10+, Flask `3.1.3`, Werkzeug `3.1.6`
- **Database:** SQLite (`sqlite3`, parameterized queries, `PRAGMA foreign_keys = ON`)
- **Frontend:** Jinja2 templates, vanilla CSS, vanilla JavaScript (no frontend frameworks)
- **Testing:** `pytest` `8.3.5`, `pytest-flask` `1.3.0`

---

## Getting Started


### 1. Create and activate a virtual environment

**Windows (PowerShell):**
```powershell
python -m venv venv
venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the application

```bash
python app.py
```

Open **`http://127.0.0.1:5001`** in your browser. (The app runs on port **5001**, not Flask's default 5000.)

On first run, `app.py` automatically creates `spendly.db` and seeds a demo account with 8 sample expenses:

| Email | Password |
| --- | --- |
| `demo@spendly.com` | `demo123` |

---

## Running Tests

```bash
# Run all tests
pytest

# Run a specific test file
pytest tests/test_07-add-expense.py

# Run a specific test by name
pytest -k "test_name"

# Run with output visible
pytest -s
```

---

## Project Structure

```text
EXPENSE_TRACER/
├── app.py                  # Flask app and all route handlers
├── database/
│   ├── db.py               # SQLite connection, schema init, auth helpers, seed data
│   └── queries.py          # Expense CRUD, summary stats, and breakdown queries
├── templates/
│   ├── base.html           # Shared layout extended by all pages
│   ├── landing.html        # Home page
│   ├── login.html          # Sign-in page
│   ├── register.html       # Account creation page
│   ├── profile.html        # Dashboard (stats, transactions, filters, breakdown)
│   ├── add_expense.html    # Add expense form
│   ├── edit_expense.html   # Edit expense form
│   ├── analytics.html      # Coming soon analytics page
│   ├── terms.html          # Terms and conditions
│   └── privacy.html        # Privacy policy
├── static/
│   ├── css/                # Global and page-specific stylesheets
│   └── js/
│       └── main.js         # Vanilla JS interactions
├── tests/                  # pytest suites
├── pytest.ini              # pytest configuration
├── requirements.txt        # Python dependencies
└── CLAUDE.md               # Project guidelines and conventions for Claude Code
```

---

## Routes

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/` | Landing page |
| `GET`, `POST` | `/register` | Create a new account |
| `GET`, `POST` | `/login` | Sign in to an existing account |
| `GET` | `/logout` | Clear session and sign out |
| `GET` | `/profile` | User dashboard with date-filtered stats & expenses |
| `GET` | `/analytics` | Analytics page (Coming Soon) |
| `GET`, `POST` | `/expenses/add` | Add a new expense |
| `GET`, `POST` | `/expenses/<id>/edit` | Edit an existing expense |
| `POST` | `/expenses/<id>/delete` | Delete an expense |
| `GET` | `/terms` | Terms and Conditions |
| `GET` | `/privacy` | Privacy Policy |

---

## Built With Claude Code

This project was developed with the help of **Claude Code** — using its project instructions (`CLAUDE.md`), feature specs, custom agents, and commands under `.claude/` to plan, build, review, and test features iteratively.

---

## License

This project is open for personal learning and use.
