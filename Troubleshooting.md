# Troubleshooting

| Problem | Fix |
|---|---|
| Bot offline after reboot | `pm2 save && pm2 startup` once, then `pm2 resurrect` |
| Downloads cap at 50MB | `TELEGRAM_API_BASE` not set or Bot API box down — `curl http://BOTAPI-IP:8081` |
| YouTube "confirm you are not a bot" | add cookies — [[Cookies]] |
| 409 conflict on start | another instance of the same token runs: `pm2 delete old-name` |
| Bot not responding at all | `pm2 logs zaptdl` — check the token in `.env` |
| Age-restricted fails | cookies expired or missing — [[Cookies]] |
