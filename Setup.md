# Setup — from zero to working bot

No coding needed. Pick ONE hosting option and follow every step in order.

## Hosting comparison

| Option | Cost | Difficulty | 2GB uploads? | Best for |
|---|---|---|---|---|
| [Render.com](https://render.com) | free (sleeps when idle) | easiest | no (50MB) | first-timers |
| AWS EC2 | free tier 750h/month (yr 1) | medium | yes (2 boxes) | long-term free |
| Any VPS (Hetzner/Contabo/DO) | $4-6/mo | medium | yes (2 boxes) | serious use |

## Part 1 — Bot token (everyone needs this)
1. Telegram → **@BotFather** → send `/newbot` → choose name + username ending in `bot`
2. Copy the **token** (`123456789:AAHfj...` style). Keep it secret.
3. Get your admin ID: Telegram → **@userinfobot** → it replies with your **Id** number.

## Part 2A — Render.com (10 minutes, no server)
1. Fork [the repo](https://github.com/Phoenix1185/zaptdl)
2. [render.com](https://render.com) → **New +** → **Background Worker** → connect your fork
3. Build command: `npm install` · Start command: `node bot.js`
4. Environment: `BOT_TOKEN` = your token, `ADMIN_IDS` = your ID
5. **Create Worker** → send the bot a YouTube link ✅

## Part 2B — AWS EC2 (free tier, full power incl. 2GB)
### Bot box
1. [EC2 console](https://console.aws.amazon.com) → Launch instance → Ubuntu 24.04, t4g.small (or t3.small), create + download the `.pem` key
2. Connect: `ssh -i your-key.pem ubuntu@BOX-IP`
3. Install everything:
```bash
sudo apt update && sudo apt -y upgrade
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash - && sudo apt -y install nodejs
sudo npm install -g pm2
git clone https://github.com/Phoenix1185/zaptdl.git && cd zaptdl && npm install
cp .env.example .env && nano .env   # fill BOT_TOKEN + ADMIN_IDS
pm2 start bot.js --name zaptdl && pm2 save
```
### 2GB box (Telegram Bot API server)
1. Launch a SECOND box the same way
2. Compile the Bot API server (10-20 min):
```bash
sudo apt update && sudo apt -y install cmake g++ libssl-dev zlib1g-dev make git
git clone --recursive https://github.com/tdlib/telegram-bot-api.git && cd telegram-bot-api
mkdir build && cd build && cmake -DCMAKE_BUILD_TYPE=Release .. && cmake --build . -j 2
sudo cp telegram-bot-api /usr/local/bin/
```
3. Get **api_id + api_hash** at [my.telegram.org](https://my.telegram.org) → API development tools
4. Run it: `pm2 start "telegram-bot-api --api-id=ID --api-hash=HASH --local --http-port=8081" --name tgbotapi && pm2 save`
5. Security groups: allow TCP 8081 between the two boxes private IPs only
6. On the bot box: `.env` → `TELEGRAM_API_BASE=http://BOTAPI-PRIVATE-IP:8081` → `pm2 restart zaptdl`
7. Send a big video — 2GB uploads dey live 🔥
### Survive reboot (both boxes)
`pm2 save && pm2 startup` (follow the line it prints)

## Part 2C — Other VPS
Same as 2B steps "install everything" onward: `ssh root@SERVER-IP` and go.

## Costs
| Setup | Monthly |
|---|---|
| Render free | ₦0 (50MB cap, sleeps) |
| AWS free tier yr 1 | ₦0 (2 boxes) |
| AWS after yr 1 | ~$25-30 (2 boxes) |
| Single VPS | ~$4-6 |
