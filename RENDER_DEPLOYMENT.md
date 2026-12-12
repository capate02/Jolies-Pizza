# Deploy Jolie's Pizza to Render

The backend runs as a Render Node web service. The frontend can either be served by that service or deployed separately to Vercel. The Vercel configuration proxies frontend API requests to Render.

## Repository layout

- `frontend/` contains the customer, staff, and admin pages, shared browser assets, and images.
- `backend/` contains the Node.js server, database connection, and migrations. The server serves static files from `frontend/`.

## Before you deploy

1. Push this repository to a Git provider that Render can access.
2. Create a MySQL database reachable from the Render service. For a Render-hosted database, follow Render's [MySQL deployment guide](https://render.com/docs/deploy-mysql) and keep the database private to the same Render workspace. The database needs persistent storage.
3. Import the existing Jolie's Pizza database into the new MySQL database if you want to keep your current users, menu, orders, and business data. This project does not include a full SQL dump of the existing database.

## Create the Render service

1. In Render, choose **New → Blueprint** and connect this repository.
2. Render reads `render.yaml` and creates the `jolies-pizza` web service.
3. Provide the database host, username, and password. Keep the database host private; do not expose database credentials in frontend files or commit them to Git. For Render-only hosting, set `APP_BASE_URL` to the Render URL; for split hosting, use the Vercel URL as described below.
4. Set the optional integration environment values below in the Render service before relying on those features. Wait for the deploy and confirm the service health check at `/healthz` succeeds.

The Blueprint uses the `free` web service plan to make initial setup straightforward. Free web services can spin down when idle; choose a paid plan in Render if the restaurant needs the service to stay continuously available.

## Deploy the frontend to Vercel

1. Import the `capate02/Jolies-Pizza` GitHub repository into Vercel.
2. Set the Vercel project's **Root Directory** to `frontend` and its framework preset to **Other**. This is a static HTML/CSS/JavaScript site; no build command is needed.
3. Deploy the `master` branch. `frontend/vercel.json` sends `/api/*` and `/healthz` to `https://jolies-pizza.onrender.com`, and serves `frontend/login.html` at `/`.
4. In Render's Environment settings, set `APP_BASE_URL` to the Vercel production URL (for example, `https://your-project.vercel.app`). This makes checkout return to the frontend.
5. If Google sign-in is enabled, add the Vercel production origin to the Google OAuth client's **Authorized JavaScript origins**.

Check both `https://your-project.vercel.app/` (login page) and `https://your-project.vercel.app/healthz` (`ok`). The health endpoint is proxied to Render, so it may take longer to respond when Render's free service is waking up.

## Optional integrations

Add these in the Render service's **Environment** page if the matching feature is needed:

- `GOOGLE_CLIENT_ID` for Google sign-in. In Google Cloud Console, add the exact deployed frontend HTTPS origin to **Authorized JavaScript origins** for this OAuth Web client (`https://your-service.onrender.com` for Render-only hosting, or the Vercel production domain for split hosting). The screenshot's `Error 400: origin_mismatch` is fixed by that provider-side origin registration; a code change cannot authorize an unregistered domain.
- `GOOGLE_MAPS_API_KEY` for delivery maps. Restrict the browser key to the frontend's deployed domain and the required Maps APIs.
- `PAYMONGO_SECRET_KEY` and `PAYMONGO_WEBHOOK_SECRET` for customer GCash checkout. Use a PayMongo secret key (`sk_test_…` or `sk_live_…`), configure the `checkout_session.payment.paid` webhook to `https://your-service.onrender.com/api/webhooks/paymongo`, and apply the payment-field migration in `backend/migrations/001_add_paymongo_payment_fields.sql` to the production database before accepting orders. The checkout return URL uses `APP_BASE_URL`, which should be the Vercel URL in split hosting.
- `GCASH_ACCOUNT_NAME`, `GCASH_ACCOUNT_NUMBER`, and `GCASH_QR_IMAGE_URL` for staff walk-in GCash instructions.

Never put secret keys in the customer, staff, or admin HTML/JavaScript files.

## Redeploying

Render deploys updates from the connected Git branch. Push changes to that branch, then review the service's deploy log if a build or startup fails. The service requires the pre-existing core MySQL tables; startup migrations add the app's newer feature tables and columns.
