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

## Tech stack

- **Frontend:** Next.js 16, React 19, TypeScript
- **Extension:** Chrome Manifest V3, Phantom wallet, Solana web3.js
- **Backend:** Node.js, Express 5, Solana web3.js on devnet

## Backend API

The server runs on port 3001 by default.

| Method | Route | What it does |
| --- | --- | --- |
| GET | `/api/creator/:channelName` | Looks up a creator's wallet |
| POST | `/api/creator` | Registers a creator |
| POST | `/api/build-transaction` | Builds a SOL transfer for the viewer to sign |
| POST | `/api/record-tip` | Saves a tip after it goes through |
| GET | `/api/health` | Health check |

## Running

```bash
cd frontend && npm install && npm run dev
cd backend/backend && npm install && node server.js
```

## Credits

This project was presented at Hacklytics 2026. The original reference is https://github.com/AtCloudDiwash/flashtip.
