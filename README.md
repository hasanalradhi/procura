# Procura

Procura is a general-purpose tender management platform. Buyers publish and monitor procurement requests; vendors submit competitive bids and follow ranked activity as it updates.

## Live application

- Frontend: [procura-tender.vercel.app](https://procura-tender.vercel.app)
- API: [procura-tender-api.onrender.com](https://procura-tender-api.onrender.com)
- API health: [procura-tender-api.onrender.com/api/health](https://procura-tender-api.onrender.com/api/health)

## Technology

- Angular 22 frontend
- Node.js and Express API
- MongoDB with Mongoose
- Render-ready API and Vercel-ready frontend configuration

## Local setup

Requirements: Node.js 22 or newer, npm, and MongoDB.

1. Install dependencies with `npm --prefix backend ci` and `npm --prefix frontend ci`.
2. Copy `backend/.env.example` to `backend/.env`. Defaults use a local `procura` database; set `MONGODB_URI` for another deployment.
3. Optionally seed an empty database with `npm run seed`.
4. Run the API with `npm start` and Angular with `npm run start:frontend`.

The frontend runs at `http://localhost:4200`, the API at `http://localhost:3000`, and its health check at `http://localhost:3000/api/health`.

## Verification

```bash
npm test
npm run build
npm run audit:production
```

## Deployment

The root `render.yaml` defines the `procura-tender-api` service. Connect it as a Render Blueprint only if you want the service managed as infrastructure as code. Provide secret `MONGODB_URI`, set `FRONTEND_URL` to `https://procura-tender.vercel.app`, and allow the service's outbound IP ranges in MongoDB Atlas.

For Vercel, import the repository with `frontend` as its Root Directory. The production Angular environment uses `https://procura-tender-api.onrender.com/api`, and `frontend/vercel.json` supplies the output directory and SPA fallback.

Verify dashboard loading, tender creation and detail navigation, bidding, polling, direct route refreshes, `/`, and `/api/health`. Never commit `backend/.env` or credentials.

## Root scripts

- `npm start` — start the API
- `npm run start:frontend` — start Angular locally
- `npm run seed` — seed an empty database
- `npm test` — run backend and frontend tests
- `npm run build` — build the production frontend
- `npm run audit:production` — audit production dependencies

## Configuration

| Setting | Location | Purpose |
| --- | --- | --- |
| `MONGODB_URI` | API secret | MongoDB connection |
| `MONGODB_DB_NAME` | API environment | Database name; defaults to `procura` |
| `FRONTEND_URL` | API environment | Allowed browser origins |
| `PORT` | API environment | Listener port; defaults to `3000` |
| `apiUrl` | Angular environment | API base URL ending in `/api` |

## Layout

`backend/` contains the Express API and tests, `frontend/` contains Angular and its tests, and `render.yaml` is the Render Blueprint.
