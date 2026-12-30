# SURESHOT_SHUVO (shuvo-max-ai)

Static mirror of `https://zerox-master-ai.site.je/shuvo-max-ai/?i=1` — single-page VIP overlay widget over the HGNICE register page.

## Run locally

Open `index.html` through any static server (e.g. `npx serve .` or `python -m http.server 8080`). HTTPS or localhost is required for the Firebase login gate (Web Crypto + fetch).

## Deploy on Vercel

Zero-config static site: import this repo in Vercel, Framework preset **Other**, build command none, output directory `.` (root). No environment variables needed.

## What it is

- Full-screen iframe background: `https://hgnice0.com/#/register?invitationCode=872722224008`
- Floating `SURESHOT_SHUVO` panel (30S / 1M WinGo view) reading public draw data from `draw.ar-lottery01.com` / `draw.ar-lottery02.com`
- Password gate (`ACTIVATE VIP`) verified client-side against Firebase RTDB (`shuvo-ai-66768-default-rtdb.firebaseio.com`): SHA-256 of the entered password is compared to `passwordHash`, with `passwordExpiry`, `sessions/<deviceId>` and live SSE watchers
- Win counter stored in `localStorage` (`shanto_royal_wins`)
- Anti-devtools / right-click / copy-paste script preserved from the original page

The original host's InfinityFree `aes.js` JS-challenge page was removed; the rendered page is served directly.
