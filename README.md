# Bytk Tamam - Admin

Admin panel (Vite, React, TypeScript) of the Bytk Tamam home-services project. Its job is to approve or reject new provider accounts.

The Supabase backend, customer app and project plan live in `home_services_app`. The provider app lives in `home_services_provider_app`.

## Run

Requires Node.js 22. Copy `.env.example` to `.env` and fill in the values. `.env` is ignored by Git.

```bash
npm ci
npm run dev
```

## Checks

CI runs the same commands.

```bash
npm run lint
npm run typecheck
npm run test
npm run build
```
