# Mister Trader

**A full-stack, behavior-aware trading journal and analytics platform combining a Telegram Bot companion for real-time trade capture with a FastAPI backend and React dashboard.**

---

## The Problem It Solves

Traders often struggle with fragmented data—executing trades on the go while trying to review performance and mindset later. **Mister Trader** bridges the gap between execution and reflection by letting you log trades, chart screenshots, and voice notes directly from Telegram during live sessions, while syncing everything to a structured web dashboard for deep performance and psychology analysis.

---

## Architecture Overview

```text
┌──────────────────────┐       ┌───────────────────────────┐       ┌──────────────────────┐
│   Telegram Bot       │──────▶│   FastAPI Backend         │◀──────│   React Dashboard    │
│   (app/telegram/)    │       │   (app/api/v1/, services/)│       │   (react/ - Vite)    │
└──────────────────────┘       └─────────────┬─────────────┘       └──────────────────────┘
                                             │
                                             ▼
                               ┌───────────────────────────┐
                               │   SQLite + Alembic        │
                               │   (SQLAlchemy Models)     │
                               └───────────────────────────┘
```

### Tech Stack
* **Backend:** Python, FastAPI, Uvicorn, SQLAlchemy, Alembic
* **Bot Interface:** Telegram Bot (`app/telegram/`) with FSM state management
* **Frontend:** React, Vite, Redux Toolkit, React Router, Tailwind CSS (`react/`)
* **Storage:** SQLite (`mister_trader.db`) + local media storage for chart screenshots & voice notes

---

## Core Capabilities

* **Telegram Companion (`app/telegram/`):**
  * Open and close trades directly from your phone.
  * Attach chart screenshots and voice notes to capture real-time market thoughts.
  * **Automatic Session Detection:** Automatically tags trades by market session (London, New York, or Asian) based on execution time.
* **Performance Analytics:**
  * Tracks win/loss streaks, strategy-by-strategy performance, and best-performing days/hours.
* **Psychology & Discipline Tracking:**
  * Logs emotional state, confidence levels, plan adherence, and market conditions per trade to surface behavioral patterns.
* **Web Dashboard (`react/`):**
  * Modern React + Tailwind interface for reviewing trade history, replaying voice notes, and inspecting analytics.

---

## Project Structure

```text
Mister_Trader/
├── app/
│   ├── api/v1/          # FastAPI REST endpoints
│   ├── core/            # Config & security utilities
│   ├── db/              # Database session & base setup
│   ├── models/          # SQLAlchemy ORM models
│   ├── schemas/         # Pydantic request/response schemas
│   ├── services/        # Business logic & analytics
│   ├── telegram/        # Bot handlers, keyboards & FSM states
│   └── main.py          # FastAPI application entrypoint
├── react/               # Vite + React + Tailwind frontend
├── alembic/             # Database migrations
├── scripts/             # Utility & maintenance scripts
├── .env.example         # Environment variable template
└── requirements.txt     # Python dependencies
```

---

## Local Setup

### 1. Backend & Telegram Bot
```bash
# Clone the repository
git clone https://github.com/MisterKayCodes/Mister_Trader.git
cd Mister_Trader

# Create and activate virtual environment
python -m venv venv
# Windows: venv\Scripts\activate
# Linux/macOS: source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Add your TELEGRAM_BOT_TOKEN and configuration in .env

# Run database migrations
alembic upgrade head

# Start the FastAPI server
uvicorn app.main:app --reload
```

### 2. Frontend Dashboard
```bash
cd react
npm install
npm run dev
```

---

## License

MIT License
