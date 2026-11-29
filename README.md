# Social App

A full-stack social app with posts, likes and comments, JWT authentication,
password reset by email (OTP), and Google / Facebook sign-in.

## Tech stack

| Layer | Technologies |
|---|---|
| Client | React 19, Vite, TypeScript, TanStack Router, Zustand, Axios, shadcn/ui, react-hook-form, zod |
| Server | Node.js, Express, TypeScript, Mongoose, zod, JWT, Nodemailer |
| Database | MongoDB (MongoDB Atlas in production) |
| Tests | Vitest, Supertest |
| Deployment | Docker, Docker Compose, Kubernetes, OpenShift, nginx (also Vercel / Render) |

## Features

- Register / login with access + refresh tokens (refresh token in an httpOnly cookie)
- Sign in with Google and Facebook (OAuth authorization-code flow)
- Forgot password: emailed 6-digit code, 5-attempt limit, short-lived single-use reset token
- Posts with text or image URL, likes and comments, author-only edit and delete
- Rate limiting on sensitive endpoints, request validation with zod

## Architecture

```
Browser ──► nginx (client container, :8080)
              ├── /api/*  ──► Express server (:3000) ──► MongoDB
              └── /*      ──► static React build (SPA fallback)
```

In every container setup nginx is the single entry point, so the browser sees one
origin: no CORS and no cross-site cookies.

## Project structure

```
social-app/
├── client/                 React app (+ Dockerfile, nginx.conf)
├── server/                 Express API (+ Dockerfile)
│   └── src/
│       ├── controllers/    HTTP handlers
│       ├── services/       business logic (auth, mail, oauth, posts)
│       ├── repo/           database access
│       ├── models/         Mongoose schemas
│       ├── routers/        route definitions
│       ├── middlewares/    auth, validation, rate limits, error handler
│       ├── validations/    zod schemas
│       ├── utils/          config, logger, errors
│       └── tests/          unit and e2e tests
├── k8s/                    Kubernetes manifests
├── openshift/              OpenShift route
├── docker-compose.yml
└── README.md
```

## Getting started (local development)

Requirements: Node.js 20+, a MongoDB instance (local or Atlas).

```bash
# server
cd server
cp .env.example .env        # fill in the values
npm install
npm run dev

# client (in another terminal)
cd client
npm install
npm run dev                 # http://localhost:5173
```

## Environment variables

### Server (`server/.env`)

| Variable | Required | Description |
|---|---|---|
| `MONGO_URI` | no | MongoDB connection string (default: local) |
| `JWT_SECRET`, `JWT_REFRESH_SECRET`, `JWT_RESET_SECRET` | yes | Secrets for access, refresh and password-reset tokens (use different values) |
| `JWT_ACCESS_EXPIRES_IN`, `JWT_REFRESH_EXPIRES_IN`, `JWT_RESET_EXPIRES_IN` | no | Token lifetimes (`1h`, `7d`, `10m`) |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM` | yes | Email delivery (Gmail needs an App Password) |
| `OTP_EXPIRES_MINUTES` | no | Reset code lifetime (default 10) |
| `CLIENT_URL` | no | Public URL of the client, used for CORS and redirects |
| `SERVER_URL` | no | Public URL of the server, used for OAuth redirect URIs |
| `TRUST_PROXY` | no | Number of proxies in front of the server (default 1) |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | no | Enables Google sign-in |
| `FACEBOOK_APP_ID`, `FACEBOOK_APP_SECRET` | no | Enables Facebook sign-in |
| `PORT`, `NODE_ENV`, `LOG_LEVEL` | no | Runtime settings |

### Client

| Variable | Description |
|---|---|
| `VITE_API_URL` | API base URL, baked in at build time (`/api` in Docker) |

## API overview

| Method | Path | Description |
|---|---|---|
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Sign in |
| POST | `/api/auth/refresh` | New access token from the refresh cookie |
| POST | `/api/auth/logout` | Sign out |
| GET | `/api/auth/me` | Current user |
| POST | `/api/auth/forgot-password` | Email a reset code |
| POST | `/api/auth/verify-otp` | Verify the code, receive a reset token |
| POST | `/api/auth/reset-password` | Set a new password |
| GET | `/api/auth/google`, `/api/auth/facebook` | Start social sign-in |
| GET | `/api/auth/{provider}/callback` | Social sign-in callback |
| * | `/api/posts...` | Posts, likes and comments |
| GET | `/api/health` | Health check |

## Tests

```bash
cd server
npm test
```

## Run with Docker Compose

```bash
cp .env.example .env        # fill in secrets
docker compose up --build -d
docker compose ps
curl -i http://localhost:8080/api/health
```

Open http://localhost:8080. Stop with `docker compose down` (add `-v` to delete the database volume).

When using social sign-in, register these redirect URIs with the providers:
`http://localhost:8080/api/auth/google/callback` and
`http://localhost:8080/api/auth/facebook/callback`.

## Kubernetes

```bash
kubectl create namespace social-app
cp k8s/secret.example.yaml k8s/secret.yaml        # fill in secrets
kubectl apply -n social-app -f k8s/configmap.yaml -f k8s/secret.yaml \
  -f k8s/server.yaml -f k8s/client.yaml
kubectl port-forward -n social-app svc/client 8080:80
```

Set `CLIENT_URL` and `SERVER_URL` in `k8s/configmap.yaml` to the URL you use in the
browser, and `TRUST_PROXY` to the number of proxies in front of the server.
Use `k8s/ingress.yaml` to expose the app (TLS is required in production).

## OpenShift

```bash
oc new-project social-app
oc apply -f k8s/configmap.yaml -f k8s/secret.yaml -f k8s/server.yaml -f k8s/client.yaml
oc apply -f openshift/route.yaml
oc get route social-app
```

Then set `CLIENT_URL` and `SERVER_URL` to the route host and restart the server:
`oc rollout restart deployment/server`.

## Security notes

- Secrets are never baked into images; they are injected at runtime.
- Passwords are hashed with bcrypt; reset codes are stored as hashes.
- Registration does not verify email ownership yet; adding verification is recommended
  before accepting real users (it matters for linking social accounts by email).
- Rate limiting is in-memory and counted per instance.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Server exits on start with `Invalid environment variables` | A required variable is missing |
| `redirect_uri_mismatch` | `SERVER_URL` differs from the URI registered with the provider |
| Login works but refresh fails | `CLIENT_URL` / cookie settings do not match the URL in the browser |
| Everyone gets `429` | `TRUST_PROXY` does not match the number of proxies |
| Page refresh returns 404 | The SPA fallback (`try_files ... /index.html`) is missing |