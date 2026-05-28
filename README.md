# Expense Tracker

A full-stack expense tracking application for recording income, tracking expenses, and viewing a simple financial dashboard. The project uses a React frontend with a Flask REST API backend and stores data in SQLite during development.

## Features

- User registration and login
- JWT-based protected API routes
- Add, view, and delete expenses
- Add, view, and delete income records
- Dashboard summary for total income, total expenses, and current balance
- Spending breakdown by expense category
- Charts for income vs expenses and category-wise spending

## Tech Stack

### Frontend

- React
- Vite
- React Router
- Axios
- Tailwind CSS
- Recharts
- Lucide React icons
- Framer Motion

### Backend

- Python
- Flask
- Flask-SQLAlchemy
- Flask-Bcrypt
- Flask-CORS
- PyJWT
- SQLite

## Project Structure

```text
expense_tracker/
+-- backend/
|   +-- app/
|   |   +-- models/          # User, income, and expense database models
|   |   +-- routes/          # Auth, income, expense, and dashboard API routes
|   |   +-- utils/           # JWT authentication helpers
|   |   +-- extensions.py    # Shared Flask extensions
|   |   +-- __init__.py      # Flask app factory
|   +-- config/
|   |   +-- config.py        # Development and production config
|   +-- requirements.txt
|   +-- run.py
+-- frontend/
|   +-- src/
|   |   +-- components/      # Shared UI components
|   |   +-- context/         # Auth context
|   |   +-- pages/           # Login, register, and dashboard pages
|   |   +-- services/        # Axios API client
|   |   +-- main.jsx
|   +-- package.json
|   +-- vite.config.js
+-- run_server.py            # Backend entry point
```

## How It Works

1. A user registers or logs in from the React frontend.
2. The Flask backend validates the credentials and returns a JWT token.
3. The frontend stores the token in `localStorage`.
4. Axios sends the token with protected API requests using the `Authorization: Bearer <token>` header.
5. The backend uses the token to identify the current user.
6. Income and expense records are saved per user.
7. The dashboard calculates totals and category summaries from the database.

## Getting Started

### Prerequisites

- Python 3.9 or newer
- Node.js and npm

### Backend Setup

From the project root:

```bash
cd expense_tracker
python -m venv venv
venv\Scripts\activate
pip install -r backend\requirements.txt
python run_server.py
```

The backend runs at:

```text
http://localhost:5000
```

### Frontend Setup

Open a second terminal:

```bash
cd expense_tracker\frontend
npm install
npm run dev
```

The frontend usually runs at:

```text
http://localhost:5173
```

## Environment Variables

### Backend

The backend works with development defaults, but these variables can be set for safer configuration:

```env
FLASK_ENV=development
SECRET_KEY=your-flask-secret-key
JWT_SECRET_KEY=your-jwt-secret-key
DATABASE_URL=your-production-database-url
```

### Frontend

Create `frontend/.env` if the API URL changes:

```env
VITE_API_URL=http://localhost:5000/api
```

## API Endpoints

### Authentication

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/auth/register` | Create a new user account |
| POST | `/api/auth/login` | Log in and receive a JWT token |

### Expenses

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/expenses/` | Get all expenses for the logged-in user |
| POST | `/api/expenses/` | Add a new expense |
| DELETE | `/api/expenses/<id>` | Delete an expense |

### Income

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/income/` | Get all income records for the logged-in user |
| POST | `/api/income/` | Add a new income record |
| DELETE | `/api/income/<id>` | Delete an income record |

### Dashboard

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/dashboard/stats` | Get total income, total expenses, balance, and category breakdown |

## Example Request Bodies

### Register

```json
{
  "username": "john",
  "email": "john@example.com",
  "password": "password123"
}
```

### Login

```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

### Add Expense

```json
{
  "amount": 250,
  "category": "Food",
  "description": "Groceries",
  "date": "2026-05-28T10:00:00"
}
```

### Add Income

```json
{
  "amount": 5000,
  "source": "Salary",
  "date": "2026-05-28T10:00:00"
}
```

## Database

In development, the app uses SQLite with this database file:

```text
instance/expense_tracker_api.db
```

Database tables are created automatically when the Flask app starts.

## Useful Commands

### Backend

```bash
python run_server.py
```

### Frontend

```bash
npm run dev
npm run build
npm run lint
```

## Notes

- Protected routes require a valid JWT token.
- The frontend API client defaults to `http://localhost:5000/api`.
- Development secrets in `config.py` should be replaced before production use.
- The local `venv`, `__pycache__`, and SQLite database should not be committed to source control.
