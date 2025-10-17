README — Railway (Cron Job, English Alerts)

This package runs a single scan each time Railway Scheduler triggers it.
It scans Binance USDT perpetual pairs on 1H/2H/4H/1D and alerts to Telegram.

Steps (Deploy from GitHub repo)
-------------------------------
1) Create a GitHub repo and upload these files:
   - scan_bot.py
   - requirements.txt
   - railway.json  (optional but recommended)
   - README_RAILWAY.txt
2) Create your Railway project → Deploy from GitHub.
3) After first deploy, go to: Schedules → Add Schedule
   - Command:  python scan_bot.py
   - Cron:     0 * * * *     (every hour)
   - Enabled:  On
4) Check Deployments → Logs. You should receive a Telegram message on each run.

Env Vars (optional)
-------------------
If you prefer, set TELEGRAM_TOKEN and CHAT_ID as Environment Variables in Railway.
This build also works without env vars because the values are embedded in scan_bot.py.
