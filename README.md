# salon-frontend

Customer site for a makeup studio booking platform: browse services, packages,
staff and before/after photos, book with OTP verification, check or change a
booking by application ID, and leave a review.

Related repos: [salon-backend](https://github.com/Salon-Web-App/salon-backend)
(API, backoffice, worker) and [salon-infra](https://github.com/Salon-Web-App/salon-infra)
(infrastructure).

## Stack

Next.js 14 (App Router), React 18, Tailwind CSS, lucide-react. Node.js 22.

## How it talks to the backend

The browser calls `/api/...` on the same origin. In production the load
balancer or reverse proxy sends `/api/*` and `/backoffice*` to the backend and
everything else here. Because no API URL is baked in at build time, the same
image works in every environment.

Every backend call lives in [lib/api.js](lib/api.js).

## Running locally

Start the backend first (see salon-backend), then:

```bash
npm ci
BACKEND_INTERNAL_URL=http://localhost:3000 npm run dev   # http://localhost:3001
```

`BACKEND_INTERNAL_URL` turns on Next.js rewrites for `/api` and `/backoffice`.
It's read at build or dev time only and is never set for production builds.

## Container

```bash
docker build --target runtime -t salon-frontend:local .
docker run --rm -p 3001:3001 salon-frontend:local
```

The image uses Next.js standalone output and runs as a non-root user on port 3001. `GET /healthz` returns 200 for health checks.

## Checks

```bash
npm run lint
npm run format:check
npm run build
```

## License

[MIT](LICENSE)
