# Total Deals — Telegram Join Gate (Vercel + Blogger)

This repo is ready to deploy on Vercel and embed on Blogger.

## Deploy to Vercel
1. Create a GitHub repo and upload this folder's contents.
2. On Vercel: New Project → Import repo.
3. Project → Settings → Environment Variables (add for Prod/Preview/Dev):
   - BOT_TOKEN        = from @BotFather
   - CHANNEL_USERNAME = Total_Deals
   - SESSION_SECRET   = oDgK5x17uM2xYJQZq9u3Vv5T0c9sHw==
4. Deploy. Your Production URL is shown on the deployment page.

## Blogger
Use `blogger-snippet.html` as a gadget; it is already set to:
- API_BASE = https://total-deals.vercel.app
- CHANNEL_USERNAME = Total_Deals
- BOT_USERNAME = TotalDealsBot

> Keep your bot as **Admin** in your channel, else verification will fail.
