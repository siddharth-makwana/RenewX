# RenewX

RenewX is a renewable energy marketplace where producers list solar, wind and biogas energy for sale, consumers buy it, and investors fund energy projects, backed by an Express and MongoDB REST API.

## Features

- Role-based accounts for three roles: producer, consumer and investor, with signup, login and JWT-protected API routes.
- Producers create, edit and delete energy listings (energy type, units available in kWh, price per unit in INR, location) and view their sales.
- Consumers browse listings, purchase units, and view their purchase history. A purchase reduces the listing's available units, and a fully sold listing is removed.
- Investors record investments (minimum 1,000 INR) with a projected return calculated in the backend at a flat 12 percent, and can list and delete their investments.
- Separate dashboard pages for each role in the plain HTML/JavaScript site.

## Repository contents

The repository holds two front-end implementations:

- `renewx-site/` is the working application: static HTML pages with Tailwind (loaded from the CDN) and vanilla JavaScript that call the Express API in `renewx-site/backend/`.
- `green-energy-marketplace/` is a separate React 19 and Vite version of the interface (marketing pages, login and signup, and the three dashboards, routed with React Router). Its pages do not call the backend; the dashboards show static placeholder content.

## Tech stack

- Backend: Node.js, Express 4, Mongoose 7 (MongoDB), jsonwebtoken, bcryptjs, cors, nodemon (dev).
- Site: HTML, Tailwind CSS via CDN, vanilla JavaScript.
- React app: React 19, React Router 7, Vite 7, Tailwind CSS 4, ESLint.

## Project structure

```
renewx-site/
  index.html, login.html          Landing page and login/signup
  producer.html, consumer.html,
  investor.html                   Role dashboards
  js/main.js, js/dashboard.js     Auth flow and API calls
  css/styles.css, assets/         Styles, images and background videos
  backend/
    server.js                     Express entry point (port 5001)
    routes/, controllers/         auth, listings, purchase, investments
    models/                       User, Listing, Purchase, Investment
    middleware/authMiddleware.js  JWT verification and role checks
green-energy-marketplace/         React + Vite front end
assets/                           Background videos
```

## Getting started

Requirements: Node.js and a MongoDB database (for example a MongoDB Atlas cluster).

### Backend and site

```bash
cd renewx-site/backend
npm install
npm start        # or: npm run dev (nodemon)
```

The API listens on `http://localhost:5001`. Opening `http://localhost:5001/` returns a JSON health check listing the endpoints.

Then serve `renewx-site/` with any static file server, or open `renewx-site/index.html` in a browser. The front end sends requests to `http://localhost:5001/api` (set in `js/main.js` and `js/dashboard.js`).

The repository also includes `.vscode/launch.json` with debug configurations for the site and the backend.

### React app

```bash
cd green-energy-marketplace
npm install
npm run dev      # Vite dev server
npm run build    # production build
npm run lint
```

## Configuration

The backend does not read environment variables. The MongoDB connection string is set in `renewx-site/backend/server.js` and the JWT signing secret in `renewx-site/backend/middleware/authMiddleware.js`. Replace both with your own values before running the project. The port (5001) and the API base URL used by the front end are also fixed in code.

## API overview

| Area | Endpoints |
| --- | --- |
| Auth | `POST /api/auth/signup`, `POST /api/auth/login`, `GET /api/auth/me` |
| Listings | `GET /api/listings`, `GET /api/listings/my`, `POST /api/listings`, `PUT /api/listings/:id`, `DELETE /api/listings/:id` |
| Purchases | `POST /api/purchase/:listingId`, `GET /api/purchase/my`, `GET /api/purchase/producer-sales` |
| Investments | `POST /api/investments`, `GET /api/investments/my`, `DELETE /api/investments/:id` |

Write routes are restricted by role: listings and sales to producers, purchases to consumers, investments to investors.

## License

The code is released under the MIT License; see [LICENSE](LICENSE). Media files under `assets/` are not covered by it.
