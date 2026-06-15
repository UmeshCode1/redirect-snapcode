# Snapcode Redirect to Tally Form

This repository provides an instantaneous redirect to the Tally form [https://tally.so/r/gDO76J](https://tally.so/r/gDO76J).

## How it Works

1. **Edge-Level Redirection**: Configured in `vercel.json`, Vercel will instantly redirect any request (`/*`) at the routing level (HTTP 307 redirect), ensuring maximum speed and performance.
2. **Elegant Fallback Page**: In the rare event that JavaScript is disabled or a browser doesn't execute the redirect immediately, a beautiful, premium fallback landing page (`index.html`) is served, offering a gorgeous glassmorphic loading screen and a manual link button.

## Vercel Deployment

Deploying this is simple:

1. Import this repository in Vercel.
2. Select **Other** as the framework preset (or keep the default).
3. Click **Deploy**.

No build steps are required.
