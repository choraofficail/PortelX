# Portel X

Local development:
1. Copy `.env.local` from the template and fill secrets.
2. Install deps:
   npm install
3. Start dev server (no explicit ports in code):
   npm run dev
4. Open http://localhost:3000

Notes:
- All server logic must live in pages/api/*.js (serverless API routes).
- Do not add app.listen() or use process.env.PORT.
- Trainer background scheduling via TRAIN_INTERVAL_MINUTES will setInterval() (useful only in persistent environments). On Vercel, use a scheduled job (Cron) to POST /api/ai/trainNow with x-internal-token header.

Vercel deployment:
1. Push to a Git repo (GitHub/GitLab/Bitbucket).
2. Import project into Vercel.
3. Set environment variables in Vercel dashboard (MONGODB_URI, JWT_SECRET, AI_INTERNAL_TOKEN, etc).
4. Add a Vercel Cron (Scheduler) or an external cron to POST /api/ai/trainNow (use x-internal-token header).
5. Deploy — Vercel runs serverless functions for pages/api and standard static/SSR pages. No ports required.

---
