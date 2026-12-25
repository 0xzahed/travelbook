# TravelBook

A tour booking dashboard for travel agencies. It tracks the seats on every tour and refuses a booking that does not fit.

## Features

- Tours with destination, dates, price and capacity
- Live seat count and a sold-out state
- Capacity guard: confirmed seats cannot go over the limit
- Cancellations and revenue

## Getting started

You need Node.js 20.9 or newer.

```bash
git clone https://github.com/0xzahed/travelbook.git
cd travelbook
npm install
npm run dev
```

Open http://localhost:3000 and use the demo data button to fill the dashboard.

## Configuration

Everything is optional. To change a setting, create a `.env.local` file in the project root:

```bash
MONGODB_URI=mongodb://localhost:27017/travelbook
```

Without `MONGODB_URI` the app saves to a local file in `.data/`, which is git-ignored.

## API

| Route | Methods | Purpose |
|---|---|---|
| `/api/tours` | GET, POST, DELETE | Manage tours |
| `/api/bookings` | GET, POST, PATCH | List, create and cancel bookings |
| `/api/seed` | POST | Add demo data |

## Project structure

```text
app/       dashboard page and API routes
lib/       business rules, storage and database connection
models/    Mongoose schemas
```

## Good to know

- There is no login yet. Add authentication before putting real customer data in it or hosting it publicly.

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS 4 and Mongoose.
