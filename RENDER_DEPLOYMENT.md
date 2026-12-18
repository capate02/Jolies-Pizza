# Jolie's Pizza deployment

## Project folders

- `FRONTEND/` contains the admin, staff, and customer pages, browser scripts, styles, shared files, and images.
- `BACKEND/` contains the Node.js API, MySQL connection, migrations, dependency manifest, and local environment template.
- The backend serves `FRONTEND/` from the website root, preserving URLs such as `/Customer/home.html` and `/login.html`.

## Run locally

From the project root, run `npm ci --prefix BACKEND`, create `BACKEND/.env` using `BACKEND/.env.example` as a template, then start the server with `npm --prefix BACKEND start`. Fill in the database and optional integration values in the local `.env`; never commit it.

## Deploy the API and site to Render

The root `render.yaml` configures one Node web service. Connect the repository to Render as a Blueprint and let it use the commands in that file. Add the database connection values and optional integration secrets in Render's Environment settings. `APP_BASE_URL` should be the public URL where customers use the site. The service health check is `/healthz`.

The service expects the existing Jolie's Pizza MySQL tables. Apply database migrations when instructed below and retain a database backup before schema changes.

## Optional static frontend on Vercel

`FRONTEND/vercel.json` can proxy API and health requests to `https://jolies-pizza.onrender.com` and route `/` to `login.html`. If using this option, set the Vercel project's root directory to `FRONTEND` and framework preset to Other. Set Render's `APP_BASE_URL` to the Vercel production URL, and add that domain to Google OAuth's authorized JavaScript origins.

The Render service alone can also serve the frontend, so a separate Vercel deployment is optional.

## Optional integrations

- `GOOGLE_CLIENT_ID`: Google sign-in. Add the deployed customer website origin to the OAuth client's authorized JavaScript origins.
- `GOOGLE_MAPS_API_KEY`: customer and staff delivery maps. Restrict it to the deployed website and required APIs.
- `PAYMONGO_SECRET_KEY` and `PAYMONGO_WEBHOOK_SECRET`: GCash checkout. Configure the `checkout_session.payment.paid` webhook at `https://your-service.onrender.com/api/webhooks/paymongo` and apply `BACKEND/migrations/001_add_paymongo_payment_fields.sql` before accepting payments.
- `GCASH_ACCOUNT_NAME`, `GCASH_ACCOUNT_NUMBER`, and `GCASH_QR_IMAGE_URL`: staff walk-in GCash instructions.

Never put secret keys in customer, staff, or admin files. The sample values in `BACKEND/.env.example` are placeholders.

## Redeploy

Push the finalized changes to the branch connected to Render, then review the deployment log and confirm `/healthz` responds successfully. The Render dashboard must be connected to the same GitHub repository and branch that contains the finalized `FRONTEND/` and `BACKEND/` folders.
