# Frontend

Next.js (React, TypeScript, Tailwind CSS) app for Trailmark. Built and tested by Kishan S. The backend is FastAPI, and everything it exposes is listed in [`../docs/API.md`](../docs/API.md).

## Run

```bash
npm install
npm run dev
npm test
```

Setup and variables are in the [main README](../README.md#frontend).

## Talking to the backend

- Base URL comes from `NEXT_PUBLIC_API_URL` (local default `http://localhost:8000`)
- Login sets an HTTP-only cookie, so every request sends `credentials: "include"`
- `401` means not signed in, `403` means signed in but not allowed
- Permissions are enforced by the backend, never only by hiding things in the frontend

## Screens

| Screen | Who sees it |
| --- | --- |
| Login and register | everyone |
| My handovers | everyone |
| Handover setup | lead |
| Departing member's questions | departing, lead |
| Review and approval | lead |
| Incoming member's handover | incoming |
