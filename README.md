# Zyx Gen

Terminal-style Discord vanity / username availability checker. Static UI + two Vercel serverless functions.

## Deploy
1. Push this folder to a GitHub repo (`git init && git add . && git commit -m init && git push`).
2. On vercel.com: Add New > Project > import the repo. No build settings or env vars needed.
3. Open the deployed URL. Webhook and custom proxies are set in the in-app Settings (saved in your browser).

## Local dev
`npm i -g vercel && npm install && vercel dev`

## Notes
- Names are generated in the browser and checked in small batches via `/api/check`, so each function call stays well under the timeout.
- `/api/proxies` builds the base pool (up to 2,500) from public lists and is cached for 10 minutes.
- Free proxies are mostly dead/burned. Paste paid proxies in Settings for real results.
- Keep the tab open while running. Closing it stops the job.
