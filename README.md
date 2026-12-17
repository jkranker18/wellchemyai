# Wellchemy AI

A platform for delivering "food as medicine" solutions using AI agents.

## Project Structure

```
wellchemyai/
├── frontend/              # Next.js frontend application
├── backend/               # Python Flask backend
│   ├── app.py             # Flask application (POST /chat, GET /health)
│   ├── agents/            # AI agents
│   ├── data/              # Programs, meal inventory, condition-to-diet mapping
│   ├── db_connection.py   # Database configuration
│   ├── models.py          # Database models
│   ├── migrations/        # Alembic migrations
│   ├── wellchemy.db       # SQLite database
│   └── requirements.txt
├── pdfs/                  # PDF resources
└── app.py                 # Standalone OpenAI chat server, not used by the frontend
```

## Setup Instructions

### Frontend Setup
1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies. `axios` is not yet listed in `package.json`, so install it as well:
   ```bash
   npm install
   npm install axios
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

### Backend Setup
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Create and activate virtual environment:
   ```bash
   # Windows
   python -m venv venv
   .\venv\Scripts\activate
   
   # Unix/MacOS
   python3 -m venv venv
   source venv/bin/activate
   ```
3. Install dependencies. `sqlalchemy` and `alembic` (used for migrations) are not yet listed in `requirements.txt`, so install them as well:
   ```bash
   pip install -r requirements.txt
   pip install sqlalchemy alembic
   ```
4. Create a `.env` file in the `backend` directory:
   ```
   OPENAI_API_KEY=your_openai_api_key_here
   ```
   The backend will not start without this key. You can also set `USE_OPENAI=false` to turn off AI replies to general chat messages (the default is `true`). The diet and eligibility assessments still call OpenAI.
5. Start the backend server:
   ```bash
   python app.py
   ```

## Development

- Frontend runs on: http://localhost:3000
- Backend API runs on: http://localhost:5000
- Health check: http://localhost:5000/health

**macOS:** AirPlay Receiver also listens on port 5000 and can answer `localhost:5000` with a 403 error. If the chat does not load, turn off AirPlay Receiver in System Settings > General > AirDrop & Handoff.

The frontend's API URL is hard-coded in `frontend/src/services/api.ts`, and the backend accepts cross-origin requests only from `http://localhost:3000`. If you change either port, update both `frontend/src/services/api.ts` and `backend/app.py` as needed.
