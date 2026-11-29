# Cinebh UI

**Frontend for a full-stack cinema booking platform.** Browse what's on, filter showtimes, choose seats on an interactive seat map and pay by card.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![Redux](https://img.shields.io/badge/Redux_Toolkit-2-764ABC?logo=redux&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-payments-635BFF?logo=stripe&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)

**Backend:** [cinebh-api](https://github.com/edin-bajric/cinebh-api), built with Spring Boot + PostgreSQL

*Built solo during my internship at Atlantbh (Oct 2024 – Feb 2025). CI/CD and deployment were set up by the team's DevOps engineer.*

---

## About

Cinebh is a cinema web application for venues across Bosnia and Herzegovina. This repository holds the single-page app, written in React and TypeScript. It covers the whole path a visitor takes, from discovering a movie to paying for a seat.

<!--
## Screenshots

Screenshots coming soon: homepage, movie details, seat map, checkout.
Save them in docs/screenshots/ and reference them here.
-->

## Features

- **Homepage**: a carousel of featured movies, a scrolling venue menu, and paginated sections for currently showing movies, upcoming movies and venues.
- **Currently Showing / Upcoming**: search by title plus filters for city, venue, genre, showtime and date (a date range for upcoming). Results are paginated.
- **Movie details**: trailer and gallery, cast, director and writers, external ratings, a showtime picker and "See also" suggestions.
- **Accounts**: a sign-in / sign-up modal with form validation, *remember me*, and a three-step password reset by email.
- **Seat selection**: an interactive hall map with Regular, VIP and Love seats, live availability, a running total and a 5-minute session timer.
- **Checkout**: Stripe card fields with a booking summary. After payment, the ticket is created and a receipt is emailed.
- **Protected routes**: signed-out users who start a purchase are asked to sign in.

## Highlights

- **Typed end to end.** Strict TypeScript, with shared models that mirror the API's responses.
- **Clear data layer.** API clients (`services/`) are wrapped in **react-query** hooks (`hooks/`), which take care of caching, loading and error states. **Redux Toolkit** holds only client state: the auth session and the checkout in progress.
- **Forms** use **react-hook-form** with **yup** schemas for sign-in, sign-up and password reset.
- **Payments** use **Stripe Elements**: the card is tokenised in the browser, so card data never touches the backend.
- **Component architecture.** Each of the 50+ components lives in its own folder with a co-located SCSS module and an `index.ts` barrel.

## Tech stack

| | |
| --- | --- |
| **Core** | React 18, TypeScript 5, Vite 5 |
| **Routing** | React Router 6 |
| **State** | react-query (server state), Redux Toolkit (client state) |
| **Forms** | react-hook-form, yup |
| **HTTP** | axios |
| **Payments** | Stripe.js, React Stripe.js |
| **UI** | SCSS modules, Ant Design, react-icons, react-datepicker |
| **Tooling** | ESLint, Docker, nginx, Jenkins |

## Project structure

```
src/
├── pages/         route-level components
├── components/    UI components, one folder each (Component.tsx + *.module.scss + index.ts)
│   ├── Homepage/  CurrentlyShowing/  Upcoming/
│   ├── MovieDetails/
│   │   ├── TicketSection/          showtime picker
│   │   └── BuyTicket/              seat map, session timer, Stripe payment
│   ├── Authentication/             sign-in/up modal, password reset
│   └── ...                         shared: Button, Card, Pagination, SelectDropdown, ...
├── hooks/         react-query hooks + useTimer
├── services/      API clients (movies, venues, genres, projections, seats, users)
├── store/         Redux slices: auth, selectedSeats
└── utils/         types, ProtectedRoute, JWT decoding, helpers
```

## Booking flow

```
Movie page ──▶ pick city, cinema, date, showtime
    │
    ▼
/buy-ticket ──▶ seat map for the hall, choose seats, running total   (5-min session)
    │
    ▼
/buy-ticket-payment ──▶ Stripe card form
    │   1. stripe.createPaymentMethod()        (browser)
    │   2. POST /api/payments/                 (charge)
    │   3. POST /api/tickets/                  (reserve seats + email receipt)
    ▼
Confirmation popup
```

## Getting started

Requires **Node.js 18+** and a running [cinebh-api](https://github.com/edin-bajric/cinebh-api) on `http://localhost:8080`.

```sh
git clone https://github.com/edin-bajric/cinebh-ui.git
cd cinebh-ui
npm install
echo "VITE_PUBLISHABLE_KEY=pk_test_..." > .env    # Stripe publishable key
npm run dev
```

The app runs at **http://localhost:5173**. To test payments, use Stripe's test card `4242 4242 4242 4242` with any future expiry date and any CVC.

| Script | |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Type-check and build for production |
| `npm run preview` | Serve the production build |
| `npm run lint` | Run ESLint |

<details>
<summary><b>Configuration and deployment notes</b> (click to expand)</summary>

- **API URL:** set in `src/constants.ts` (`BASE_URL`, default `http://localhost:8080/api`). To send requests through the nginx proxy in the Docker image, set it to `/api`.
- **Stripe key:** `VITE_PUBLISHABLE_KEY` in `.env`. Vite reads it at build time, so it must be set before `npm run build` or `docker build`.
- **Docker:** `docker build -t cinebh-ui . && docker run -p 80:80 cinebh-ui`. nginx serves the build, falls back to `index.html` for client-side routes and proxies `/api/` to the backend container.
- **Full stack:** the [backend README](https://github.com/edin-bajric/cinebh-api#run-the-whole-stack-with-docker-compose) has a `docker-compose.yml` that runs PostgreSQL, the API and this UI together.
- **CI/CD:** `Jenkinsfile` checks out the `dev` branch, builds and pushes the Docker image, and redeploys the container.

</details>

## Known limitations

- The API URL is a hardcoded constant, not an environment variable
- Booking uses a fixed projection instead of the showtime the user selected
- Refreshing the page during checkout loses the selected seats
- Token expiry isn't checked automatically, and the venues page and ticket reservation aren't implemented

## Author

**Edin Bajrić**: [GitHub](https://github.com/edin-bajric)
