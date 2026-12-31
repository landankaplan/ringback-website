# RingBack Website

RingBack texts missed callers back in seconds from a home-service business's own number, helps book the job, and asks finished customers for a Google review. Built for plumbing, HVAC, and other home-service businesses where a missed call is a lost job.

- **Price:** $197/month, first month free, no contract
- **Live site:** https://ringback-2wr.pages.dev
- **Contact:** Ringback997@gmail.com — Rockledge, FL

## What's here

- `index.html` — the complete landing page (self-contained: inline CSS/JS, animated phone conversation, embedded demo video, missed-call calculator, pricing, FAQ; single primary CTA "Get your first month free" (email) + secondary "Watch the demo"). No build step.

## Deployment

The site is hosted on **Cloudflare Pages**, project `ringback`, production branch `main`, on the free `*.pages.dev` domain: https://ringback-2wr.pages.dev

### Redeploy (direct upload)

1. Edit `index.html` (or regenerate it and replace the file).
2. Upload to the Cloudflare Pages project `ringback`:
   - Dashboard: Cloudflare → Workers & Pages → `ringback` → Create deployment → Upload assets, **or**
   - API: get an upload token (`GET /accounts/{account_id}/pages/projects/ringback/upload-token`), upload the asset (hash = first 32 hex chars of the file's SHA-256), then create a deployment with manifest `{"/index.html": "<hash>"}` and branch `main`.
3. Verify https://ringback-2wr.pages.dev loads the new version.

### Optional: auto-deploy from GitHub

Connect this repository to the Cloudflare Pages project `ringback` (Pages project → Settings → Builds & deployments → Connect to Git) so every push to `main` deploys automatically. Build command: none. Output directory: `/`.

## Pending

- Attach a custom domain in the Pages project when available.
