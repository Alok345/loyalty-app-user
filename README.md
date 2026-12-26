# Loyalty app

A Next.js user-facing loyalty application. The repository includes Firebase integration, QR scanning, translations and PWA configuration.

## Run locally

Install Node.js and npm, then run:

```sh
npm install
npm run dev
```

The source references these client-side environment variables:

- `NEXT_PUBLIC_FIREBASE_API_KEY`
- `NEXT_PUBLIC_FIREBASE_APP_ID`
- `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN`
- `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID`
- `NEXT_PUBLIC_FIREBASE_PROJECT_ID`
- `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET`
- `NEXT_PUBLIC_FIREBASE_VAPID_KEY`

Client-side environment variables are included in the browser bundle; do not put private service credentials in them.

The application code is in [`src/`](src/). Use `npm run build` to create a production build.
