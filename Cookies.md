# Cookies 🍪

Fix "Sign in to confirm you are not a bot" and age-restricted errors.

1. Install a cookie exporter:
   - Chrome: [Get cookies.txt LOCALLY](https://chromewebstore.google.com/detail/get-cookiestxt-locally/cclecbndpnednlipjcmnfckfepnfbfln)
   - Firefox: [cookies.txt](https://addons.mozilla.org/en-US/firefox/addon/cookies-txt/)
2. Log into youtube.com with a **throwaway account** (never your main Google)
3. Click the extension on the site → export **Netscape format** → rename to `cookies.txt`
4. Copy to the server: `scp cookies.txt user@SERVER:/home/user/zaptdl/`
5. `pm2 restart zaptdl`

**Hygiene:** cookies expire (re-export every few weeks) · never commit or share cookies.txt · flagged account? use another throwaway.

Full guide: [COOKIES.md](https://github.com/Phoenix1185/zaptdl/blob/main/COOKIES.md)
