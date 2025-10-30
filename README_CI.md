# RentCambodia CI/CD Setup (GitHub Actions)

This repository contains a GitHub Actions workflow that automatically builds and deploys the frontend to Vercel and the backend to Railway when you push to `main`.

## Required GitHub Secrets
Add these secrets in your repository settings → Secrets → Actions:

- `VERCEL_TOKEN`       : Your Vercel personal token (from dashboard).
- `VERCEL_ORG_ID`      : Your Vercel organization ID.
- `VERCEL_PROJECT_ID`  : Vercel project ID for the `rentcambodia` project.
- `RAILWAY_API_KEY`    : Railway API key (project-level API key).
- `DATABASE_URL`       : Postgres connection string for Railway (will be set by Railway plugin).
- `JWT_SECRET`         : JWT secret for your backend.

## How it works
- On push to `main`, Actions installs dependencies, builds the frontend, deploys the frontend to Vercel using the `vercel` CLI, and deploys the backend to Railway using the `railway` CLI.
- The workflow assumes your frontend lives in `/frontend` and backend in `/backend` in the same repository.

## Notes / Troubleshooting
- Make sure the Vercel token has permissions to deploy the specified project.
- Railway CLI `railway up` uses the token to create/update deployments; ensure the token has access to the target project.
- If you prefer to use Vercel Git integration instead of the CLI, you can skip the `vercel` deploy step and let Vercel auto-deploy from GitHub.
