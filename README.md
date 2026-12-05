# Expense Tracker

A full-stack personal income and expense tracker. The backend is a REST API built with Node.js, Express and MongoDB. The frontend is a React dashboard that uses it.

```
expense-tracker/
├── src/          # backend: routes, controllers, models, middleware
├── server.js     # backend entry point
├── package.json  # backend dependencies
└── frontend/     # React + Vite app
```

## Features

- Add, edit and delete transactions (income or expense) with category, amount, date, payment method, currency, tags and status
- Manage categories, each with an optional budget limit
- Budget alerts: the API flags categories whose spending is over their limit, and the dashboard shows a warning
- Summary endpoint using MongoDB aggregation for total income, total expense, balance and spending per category
- Dashboard with a pie chart (spending by category) and a line chart (monthly income vs. expense)
- Filters by category and date range, plus server-side pagination
- CSV export of transactions
- Optimistic delete in the UI that rolls back if the request fails
- Schema validation and centralized error handling on the API

## Tech stack

**Backend:** Node.js, Express, MongoDB, Mongoose, dotenv, CORS
**Frontend:** React, Vite, Tailwind CSS, Chart.js

## Run it locally

You need [Node.js](https://nodejs.org/) and a MongoDB database (a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster works).

### 1. Backend

In the project root:

```
npm install
```

Create a file named `.env` in the root with:

```
MONGO_URI=your-mongodb-connection-string
PORT=3000
```

Start the server:

```
npm start
```

The API runs at `http://localhost:3000`. Opening that address in a browser shows a short "server is running" message, and `/ping` returns `{"status":"ok"}`.

### 2. Frontend

In a second terminal:

```
cd frontend
npm install
```

Create `frontend/.env` with:

```
VITE_API_URL=http://localhost:3000
```

Start the app:

```
npm run dev
```

Open the address Vite prints (usually `http://localhost:5173`).

## API endpoints

All routes start with `/api`.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/transactions` | List transactions (paginated) |
| POST | `/transactions` | Create a transaction |
| GET | `/transactions/:id` | Get one transaction |
| PUT | `/transactions/:id` | Update a transaction |
| DELETE | `/transactions/:id` | Delete a transaction |
| GET | `/transactions/export/csv` | Download transactions as CSV |
| GET | `/summary` | Totals, balance and spending per category |
| GET | `/categories` | List categories |
| POST | `/categories` | Create a category |
| GET | `/categories/:id` | Get one category |
| PUT | `/categories/:id` | Update a category |
| DELETE | `/categories/:id` | Delete a category |

## Known limitations

- There is no user authentication yet. Transactions use a placeholder user ID.
- Filters and the monthly chart work on the transactions currently loaded on the page, not on the full history.

## Author

Samira Yıldız
