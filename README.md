
"""
=============================================================
  MEMECOIN ALPHA BOT — MAIN ENTRY POINT  (v2)
  Run this file to start the bot: python main.py
=============================================================
"""

import asyncio
import logging
import sys
import os
import time
from collections import deque

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s  %(levelname)-8s  %(name)s — %(message)s",
    datefmt="%H:%M:%S",
    handlers=[
        logging.StreamHandler(sys.stdout),
        logging.FileHandler("bot.log", encoding="utf-8"),
    ]
)
logger = logging.getLogger("main")
sys.path.insert(0, os.path.dirname(__file__))

from config import settings
from trackers.wallet_tracker import WalletTracker
from trackers.telegram_monitor import TelegramMonitor
from trackers.discord_monitor import DiscordMonitor
from trackers.ai_scorer import AIScorer
from trackers.pnl_tracker import PnLTracker
from alerts.sender import AlertSender
from alerts.telegram_commands import TelegramCommandBot
from dashboard.app import start_dashboard, add_alert, update_stats
import aiohttp

recent_alerts = deque(maxlen=200)
stats_store = {
    "total_alerts": 0,
    "wallet_alerts": 0,
    "alpha_alerts": 0,
    "pnl_updates": 0,
    "last_alert_time": None,
}

alert_sender = AlertSender(settings)
ai_scorer = AIScorer(settings)
pnl_tracker = None


async def on_alert(data):
    alert_type = data.get("type", "")

    if alert_type == "alpha_call":
        async with aiohttp.ClientSession() as session:
            ai_result = await ai_scorer.score_alpha_call(
                session, data.get("message", ""), market_data=data
            )
        data["ai_score"] = ai_result.get("score", 5)
        data["ai_verdict"] = ai_result.get("verdict", "unknown")
        data["ai_reason"] = ai_result.get("reason", "")
        data["ai_scored"] = ai_result.get("ai_scored", False)

        if not ai_scorer.should_alert(ai_result):
            logger.info(
                f"AI filtered: score {ai_result.get('score')}/10 "
                f"— {ai_result.get('verdict')} — {ai_result.get('reason')}"
            )
            return
        logger.info(f"AI approved: score {ai_result.get('score')}/10 — {ai_result.get('verdict')}")

    if alert_type == "buy" and pnl_tracker:
        pnl_tracker.register_call(data)

    recent_alerts.append(data)
    add_alert(data)

    stats_store["total_alerts"] += 1
    stats_store["last_alert_time"] = time.time()
    if alert_type == "buy":
        stats_store["wallet_alerts"] += 1
    elif alert_type == "alpha_call":
        stats_store["alpha_alerts"] += 1
    elif alert_type == "pnl_update":
        stats_store["pnl_updates"] += 1

    if alert_type == "pnl_update":
        await alert_sender.send_telegram(data.get("report_text", ""))
        await alert_sender.send_discord(data.get("report_text", ""))
    else:
        await alert_sender.send_alert(data)


async def main():
    global pnl_tracker

    logger.info("=" * 55)
    logger.info("  MEMECOIN ALPHA BOT  v2  —  starting up")
    logger.info("=" * 55)

    n_wallets = sum(len(v) for v in settings.TRACKED_WALLETS.values())
    n_tg = len(settings.TELEGRAM_ALPHA_GROUPS)
    n_dc = len(settings.DISCORD_ALPHA_CHANNELS)
    ai_key = getattr(settings, "ANTHROPIC_API_KEY", "")
    ai_on = bool(ai_key and ai_key != "YOUR_ANTHROPIC_API_KEY_HERE")

    logger.info(f"  Wallets tracked : {n_wallets}")
    logger.info(f"  Telegram groups : {n_tg}")
    logger.info(f"  Discord channels: {n_dc}")
    logger.info(f"  AI scoring      : {'ENABLED' if ai_on else 'disabled (add key to settings.py)'}")
    logger.info(f"  PnL checkpoints : {getattr(settings, 'PNL_CHECKPOINTS_HOURS', [1, 6, 24])}h")
    logger.info("=" * 55)

    update_stats(wallets_tracked=n_wallets, tg_groups=n_tg, dc_channels=n_dc)

    start_dashboard(host=settings.DASHBOARD_HOST, port=settings.DASHBOARD_PORT)
    logger.info(f"Dashboard → http://localhost:{settings.DASHBOARD_PORT}")

    pnl_tracker = PnLTracker(settings, on_alert)

    bot_state = {
        "stats": stats_store,
        "recent_alerts": recent_alerts,
        "pnl_db": pnl_tracker.db,
    }

    tasks = [
        WalletTracker(settings, on_alert).run(),
        TelegramMonitor(settings, on_alert).run(),
        DiscordMonitor(settings, on_alert).run(),
        pnl_tracker.run(),
        TelegramCommandBot(settings, bot_state).run(),
    ]

    logger.info("All systems go. Bot is live.")

    try:
        await asyncio.gather(*tasks, return_exceptions=True)
    except KeyboardInterrupt:
        logger.info("Bot stopped.")
    finally:
        await alert_sender.close()


if __name__ == "__main__":
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        logger.info("Bye!")

aiohttp>=3.9.0
flask>=3.0.0
telethon>=1.36.0
discord.py>=2.3.0
python-telegram-bot>=21.0
requests>=2.31.0

# MEMECOIN ALPHA BOT — SETUP GUIDE
### Complete step-by-step for Windows (no coding experience needed)

---

## STEP 1 — Install Python

1. Open your browser and go to: https://www.python.org/downloads/
2. Click the big yellow "Download Python" button
3. Run the installer
4. **IMPORTANT:** On the first screen, tick the box that says "Add Python to PATH"
5. Click "Install Now"
6. When done, click "Close"

**Test it worked:**
- Press `Windows key + R`, type `cmd`, press Enter
- In the black window, type: `python --version`
- You should see something like: `Python 3.12.x`

---

## STEP 2 — Download and place the bot files

1. Copy the entire `memecoin_bot` folder to your Desktop
2. You should have this structure:
   ```
   memecoin_bot/
     main.py
     requirements.txt
     config/settings.py
     trackers/...
     alerts/...
     dashboard/...
   ```

---

## STEP 3 — Install bot dependencies

1. Press `Windows key + R`, type `cmd`, press Enter
2. Navigate to the bot folder by typing:
   ```
   cd Desktop\memecoin_bot
   ```
3. Install all required libraries:
   ```
   pip install -r requirements.txt
   ```
4. Wait for it to finish (takes 1-2 minutes)

---

## STEP 4 — Create your Telegram Alert Bot

1. Open Telegram on your phone
2. Search for `@BotFather` and open it
3. Send: `/newbot`
4. BotFather will ask for a name — type anything, e.g. `My Alpha Bot`
5. Then it asks for a username — must end in "bot", e.g. `myalpha_alerts_bot`
6. BotFather will give you a **token** — it looks like: `1234567890:ABCdefGHIjklMNopQRSTuvwxyz`
7. Copy that token

**Get your Chat ID:**
1. Send any message to your new bot
2. Visit this URL in your browser (replace YOUR_TOKEN):
   `https://api.telegram.org/botYOUR_TOKEN/getUpdates`
3. Look for `"chat":{"id":` — the number after it is your Chat ID

---

## STEP 5 — Create your Discord Alert Bot

1. Go to: https://discord.com/developers/applications
2. Click "New Application" → give it a name → "Create"
3. Click "Bot" on the left sidebar
4. Click "Add Bot" → "Yes, do it!"
5. Under "Token" click "Copy" (this is your Discord bot token)
6. Scroll down to "Privileged Gateway Intents"
7. Enable **"Message Content Intent"** — toggle it ON
8. Save changes

**Invite bot to your server:**
1. Click "OAuth2" → "URL Generator"
2. Tick "bot" under Scopes
3. Tick "Read Messages/View Channels" and "Send Messages" under Bot Permissions
4. Copy the generated URL and open it in your browser
5. Select your server and click "Authorize"

**Get channel IDs:**
1. In Discord, go to Settings → Advanced → Enable Developer Mode
2. Right-click any channel → "Copy ID" — that's your channel ID

**Set up a webhook (easiest way to post alerts):**
1. Go to your alert channel → Edit Channel → Integrations → Webhooks
2. Click "New Webhook" → Copy Webhook URL
3. Paste it into settings.py as `DISCORD_WEBHOOK_URL`

---

## STEP 6 — Configure the bot

1. Open the file: `config/settings.py` (right-click → Open with Notepad)
2. Fill in your details:

```python
# Paste your Telegram bot token (from Step 4)
TELEGRAM_BOT_TOKEN = "1234567890:ABCdefGHIjklMNopQRSTuvwxyz"

# Paste your Telegram Chat ID (from Step 4)
TELEGRAM_CHAT_ID = "987654321"

# Paste your Discord webhook URL (from Step 5)
DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/..."

# Add wallet addresses to track (example):
TRACKED_WALLETS = {
    "solana": [
        "9WzDXwBbmkg8ZTbNMqUxvQRAyrZzDsGYdLVL9zYtAWWM",
    ],
    "ethereum": [
        "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045",
    ],
    "bsc": [],
}
```

3. Save the file (Ctrl+S)

---

## STEP 7 — Add alpha groups to monitor

**Telegram groups:**
- In Telegram, open the alpha group
- Click the group name at the top
- The group ID is in the URL or use @username_to_id_bot
- Add it to `TELEGRAM_ALPHA_GROUPS` in settings.py (as a string with quotes)
- Note: Group IDs are negative numbers, e.g. `-1001234567890`

**For Telegram group monitoring, you also need API credentials:**
1. Go to: https://my.telegram.org
2. Log in with your phone number
3. Click "API Development Tools"
4. Create an app (fill in any name/description)
5. Copy `api_id` and `api_hash`
6. Add to settings.py:
   ```python
   TELEGRAM_API_ID = 12345678
   TELEGRAM_API_HASH = "abcdef1234567890abcdef1234567890"
   ```

**Discord channels:**
- Right-click the alpha channel → Copy ID
- Add to `DISCORD_ALPHA_CHANNELS` in settings.py

---

## STEP 8 — Run the bot!

1. Open Command Prompt (Windows key + R → cmd)
2. Navigate to the folder:
   ```
   cd Desktop\memecoin_bot
   ```
3. Start the bot:
   ```
   python main.py
   ```
4. You should see the bot starting up in green/white text

**Access the mobile dashboard:**
1. Find your PC's local IP: open a new CMD window and type `ipconfig`
2. Look for "IPv4 Address" — something like `192.168.1.5`
3. On your phone (same WiFi), open your browser
4. Go to: `http://192.168.1.5:5000`
5. You'll see the live dashboard with all alerts!

---

## STEP 9 — Keep it running (optional but recommended)

To keep the bot running even when CMD is closed, use PM2 or just keep the CMD window open.

For always-on hosting, consider a cheap VPS (~$5/month):
- Contabo: https://contabo.com
- Hetzner: https://hetzner.com
- DigitalOcean: https://digitalocean.com

---

## TROUBLESHOOTING

**"python is not recognized"** → Reinstall Python and make sure to tick "Add to PATH"

**Bot starts but no alerts** → Check settings.py has the right tokens and wallet addresses

**Telegram errors** → Make sure your bot token is correct and you've messaged the bot first

**Discord errors** → Make sure Message Content Intent is enabled and webhook URL is pasted

**Can't access dashboard on phone** → Make sure PC and phone are on the same WiFi network

---

## HOW TO FIND GOOD WALLETS TO TRACK

1. Go to https://dexscreener.com — find a recent gem that 10x'd
2. Look at the transaction history — find wallets that bought early
3. Check those wallets on Solscan (Solana) or Etherscan (ETH)
4. If they have a history of buying early gems, add them to settings.py

Good sources for smart wallets:
- https://gmgn.ai — wallet tracking
- https://app.cielo.finance — wallet PnL tracking
- https://debank.com — multi-chain portfolio tracker
