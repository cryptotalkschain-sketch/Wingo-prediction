
WinGo Predictor – Vercel-ready (Simple HTML + Serverless proxy)

Files:
- index.html       : static UI (auto-refresh every 10s)
- api/fetch.js     : Vercel serverless proxy function (call /api/fetch?url=...)
- README.txt       : this file

Deploy on Vercel:
1. Create a GitHub repo and push these files at repo root (include api/ folder).
2. Import project into Vercel (https://vercel.com/new) and deploy. No build step needed.
3. Open https://<your-site>.vercel.app/ to view the live app.

Notes:
- The client calls /api/fetch with the encoded target URL; the serverless function fetches that target and returns it.
- If the API changes structure, edit index.html's parseRecords() to match the JSON keys.
- Prediction uses simple frequency over the last returned records; 0-4 => Small, 5-9 => Big.
