# Railway deployment

This project includes `railway.json` and `Procfile`. Railway supplies the `PORT` environment variable for the web service.

## Deploy
1. Extract this ZIP and upload the project contents (the `Habib-main` folder contents) to the root of a GitHub repository.
2. In Railway, create a project using **Deploy from GitHub Repo** and select that repository.
3. In the Railway service, open **Variables** and add `ADMIN_PASSWORD` with your private admin password. To use the requested password, enter `SADIYA` in the Railway Variables UI; it is intentionally not hard-coded into this public source.
4. Add `DATA_DIR=/data`.
5. In the service, open **Volumes**, create a volume, and set its mount path to `/data`.
6. Redeploy and check the deployment logs.

## Persistent storage
The app stores users, credits, coupons, notices, teams, caches, and other runtime data under `DATA_DIR`. A Railway Volume mounted at `/data` is required to preserve this data across redeployments and restarts.

## Authentication
The dashboard and protected APIs require a registered user session. Visitors without a session are redirected to `/login`; account creation and login endpoints remain public.

## Security
Never commit `.env`, user data JSON files, private API keys, or real passwords to a public GitHub repository. Set secrets only in Railway Variables.
