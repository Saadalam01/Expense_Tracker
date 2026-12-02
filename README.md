# Expense Tracker API (No-AI REST Service)

A deterministic REST API built with **Python**, **FastAPI**, **SQLite**, **SQLAlchemy**, **aiosqlite**, and **httpx**. It does not require a separate database server or any AI/LLM service.

## Features

- **Persistent expense CRUD:** Create, list, retrieve, update, and delete expenses stored in a local SQLite database.
- **Async database access:** SQLAlchemy's async API with the `aiosqlite` driver.
- **External API integration:** Converts expenses and summarizes multi-currency expenses using live exchange rates from [Frankfurter](https://frankfurter.dev/) through `httpx.AsyncClient`.
- **Error handling:** Consistent JSON errors for validation failures, missing expenses, unsupported currencies, upstream API failures/timeouts, and unexpected errors.
- **Configuration and logging:** Environment-based settings with `pydantic-settings`, structured logs, and request IDs.
- **Automated tests:** `pytest` and `pytest-asyncio` tests using temporary SQLite databases and mocked exchange-rate responses.

## Project Structure

```text
expense-tracker-api/
├── app/
│   ├── main.py                  # FastAPI app factory and lifespan
│   ├── config.py                # Environment configuration
│   ├── database.py              # Async SQLite engine and sessions
│   ├── models.py                # SQLAlchemy Expense model
│   ├── schemas.py               # Pydantic request/response schemas
│   ├── exceptions.py            # Domain exceptions and error handlers
│   ├── logging_config.py        # Logging and request ID middleware
│   ├── repositories/
│   │   └── expenses.py          # Async SQLite CRUD operations
│   ├── services/
│   │   └── exchange_rates.py    # Async currency conversion client
│   └── routers/
│       ├── health.py            # GET /health
│       └── expenses.py          # Expense API endpoints
├── tests/
│   ├── conftest.py              # Temporary SQLite and mock API fixtures
│   ├── test_expenses_api.py     # CRUD and API tests
│   └── test_error_handling.py   # Error response tests
├── data/                        # Created automatically for the SQLite database
├── .env.example
├── .gitignore
├── pyproject.toml
├── requirements.txt
└── README.md
```

## Requirements

- Python 3.12 or newer
- pip

No separate database server is needed. SQLite stores data in a local file at `data/expenses.db` by default. The application creates the `data` directory and database tables automatically when it starts.

## Setup on Windows (PowerShell)

Open PowerShell in the project directory and run:

```powershell
# Create a virtual environment
py -m venv .venv

# Activate it
.\.venv\Scripts\Activate.ps1

# Install project dependencies
python -m pip install --upgrade pip
pip install -r requirements.txt

# Create your local environment file
Copy-Item .env.example .env

# Start the API
uvicorn app.main:app --reload --port 8000
```

If PowerShell blocks virtual-environment activation, run this command for the current terminal session, then activate again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

## Setup on macOS/Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000
```

The interactive API documentation is available at `http://127.0.0.1:8000/docs` and the health endpoint is `http://127.0.0.1:8000/health`.

## Configuration

Copy `.env.example` to `.env`. The default settings are:

| Variable | Default | Description |
| --- | --- | --- |
| `APP_NAME` | `expense-tracker-api` | Service name |
| `APP_VERSION` | `0.1.0` | Service version |
| `APP_ENV` | `development` | Runtime environment |
| `LOG_LEVEL` | `INFO` | Logging level |
| `DATABASE_URL` | `sqlite+aiosqlite:///./data/expenses.db` | Async SQLite database file |
| `EXCHANGE_RATE_API_URL` | `https://api.frankfurter.dev/v1` | Currency exchange API base URL |
| `EXCHANGE_RATE_TIMEOUT_SECONDS` | `5.0` | External API timeout |
| `DEFAULT_CURRENCY` | `USD` | Default summary currency |

To use a different SQLite file, change `DATABASE_URL` to another SQLite URL, for example:

```env
DATABASE_URL=sqlite+aiosqlite:///./data/my_expenses.db
```

## API Usage

```bash
# Health check
curl http://127.0.0.1:8000/health

# Create an expense
curl -X POST http://127.0.0.1:8000/api/v1/expenses \
  -H "Content-Type: application/json" \
  -d '{"title":"Train ticket","amount":"45.00","currency":"EUR","category":"transport","incurred_on":"2026-12-01"}'

# List expenses
curl "http://127.0.0.1:8000/api/v1/expenses?category=transport&limit=10&offset=0"

# Convert an expense
curl "http://127.0.0.1:8000/api/v1/expenses/<EXPENSE_ID>/convert?target_currency=USD"

# Summarize expenses
curl "http://127.0.0.1:8000/api/v1/expenses/summary?target_currency=USD"

# Update an expense
curl -X PATCH "http://127.0.0.1:8000/api/v1/expenses/<EXPENSE_ID>" \
  -H "Content-Type: application/json" \
  -d '{"amount":"50.00"}'

# Delete an expense
curl -X DELETE "http://127.0.0.1:8000/api/v1/expenses/<EXPENSE_ID>"
```

## Run Tests and Quality Checks

```powershell
pytest -v
ruff check .
mypy app tests
```

The tests use isolated temporary SQLite database files, so they do not modify your development database.
