# FlashTip

FlashTip lets viewers tip their favorite YouTube creators with Solana (SOL) right from the video page. A Chrome extension adds a tip button to YouTube, the viewer signs the payment with their Phantom wallet, and a dashboard shows the tips coming in.

## How it works

1. The Chrome extension puts a tip button on YouTube video pages.
2. When a viewer tips, the extension asks the backend server to build a Solana transaction.
3. The viewer approves it in Phantom, and the backend records the tip.
4. The Next.js dashboard shows totals, recent tips, top videos and weekly trends.

## Repo layout

This repo holds both parts of FlashTip.

- `frontend/` - Next.js dashboard (tips, insights, charts)
- `backend/` - Chrome extension (`manifest.json`, `src/`) and the Express server for Solana transactions (`backend/backend/`)

Original backend repo: https://github.com/Manishkatel/flashtip_backend

## Running

```bash
cd frontend && npm install && npm run dev
cd backend/backend && npm install && node server.js
```
