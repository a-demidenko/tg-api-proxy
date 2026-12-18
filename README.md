# tg-api-proxy

**English** · [Русский](README.ru.md)

A tiny [Cloudflare Worker](https://developers.cloudflare.com/workers/) that forwards requests to the
[Telegram Bot API](https://core.telegram.org/bots/api). Point any bot, script or monitoring tool at your Worker
instead of `api.telegram.org` — useful where Telegram is blocked by the network, but Cloudflare is not.

```
your server ──► https://tg-api-proxy.<your-subdomain>.workers.dev/bot<TOKEN>/sendMessage
                       │  Cloudflare edge
                       ▼
                https://api.telegram.org/bot<TOKEN>/sendMessage
```

- **One file, no dependencies** — [`worker.js`](worker.js) is under 20 lines.
- **Transparent** — path, query, method, headers and body pass through as is; Telegram's reply comes back unchanged.
- **Free** — fits easily into the Workers Free plan.

## How it works

```js
export default {
  async fetch(request) {
    const url = new URL(request.url);
    url.hostname = 'api.telegram.org'; // same path and query, different host
    url.protocol = 'https:';
    url.port = '';

    const headers = new Headers(request.headers);
    headers.delete('host'); // let fetch() set the right Host

    return fetch(url.toString(), {
      method: request.method,
      headers,
      body: ['GET', 'HEAD'].includes(request.method) ? undefined : request.body,
    });
  },
};
```

## Usage

Replace `https://api.telegram.org` with your Worker URL. Everything else stays the same.

```bash
curl -s "https://tg-api-proxy.<your-subdomain>.workers.dev/bot$BOT_TOKEN/sendMessage" \
  -d chat_id="$CHAT_ID" -d text="Hello from behind the wall"
```

```python
import requests

API = "https://tg-api-proxy.<your-subdomain>.workers.dev"
requests.post(f"{API}/bot{token}/sendMessage", data={"chat_id": chat_id, "text": "Hello"})
```

Many tools let you change the API base URL:

| Tool | Setting |
|---|---|
| Uptime Kuma | Telegram notification → *Telegram Server URL* |
| acme.sh | `TELEGRAM_BOT_URLBASE` |
| python-telegram-bot | `Application.builder().base_url(f"{API}/bot")` |
| aiogram | `TelegramAPIServer.from_base(API)` |

## Deploy

Pick **one** way. Wrangler and GitHub Actions read [`wrangler.toml`](wrangler.toml) —
set your own `account_id` there (or delete the line and Wrangler will ask).

| | How | Good for |
|---|---|---|
| **1. Wrangler** | `npx wrangler deploy` from your machine | first deploy, quick fixes |
| **2. GitHub Actions** | push to `main` → workflow runs `wrangler deploy` | this repository's default |
| **3. Workers Builds** | Cloudflare dashboard pulls the repo on push | no secrets in GitHub |
| **4. Dashboard editor** | paste `worker.js` in the browser | one-off, no tools at all |

### 1. Wrangler (CLI)

```bash
npm install
npx wrangler login     # opens a browser once
npx wrangler deploy    # prints the workers.dev URL
npx wrangler dev       # local run on http://localhost:8787
```

### 2. GitHub Actions (set up here)

[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) deploys on every push to `main` that changes
`worker.js`, `wrangler.toml` or `package*.json`. Docs-only commits do not redeploy. You can also run it by hand:
*Actions → Deploy to Cloudflare Workers → Run workflow*.

One-time setup:
1. Cloudflare → *My Profile → API Tokens → Create Token* → template **Edit Cloudflare Workers**.
2. GitHub → *Settings → Secrets and variables → Actions* → new secret `CLOUDFLARE_API_TOKEN`.

### 3. Workers Builds (Cloudflare Git integration)

Cloudflare dashboard → *Workers & Pages* → your Worker → *Settings → Builds → Connect* → choose the repository.
Cloudflare then builds and deploys on every push. Do not combine it with GitHub Actions — you will deploy twice.

### 4. Dashboard editor

*Workers & Pages → Create* → a Worker from the *Hello World* template → *Edit code* → paste `worker.js` → *Deploy*.
Quick, but the code now lives only in the dashboard: the next deploy from Git overwrites it.

## Things to know

- **The proxy is open.** Anyone who learns the URL can use it with their own bot token, and their calls count
  against your quota. Do not publish your Worker URL.
- **Quota.** Workers Free gives 100,000 requests per day per account (shared by all Workers), reset at 00:00 UTC.
  After that the Worker returns error 1027 for everyone until the reset.
- **Do not long-poll `getUpdates` through the proxy.** Each poll is a request; a forgotten poller eats the daily
  quota in hours. The proxy is meant for *sending*. To receive updates, use a webhook (Telegram calls your
  server directly) or poll from a machine that can reach Telegram itself.
- **Your bot token passes through Cloudflare.** TLS ends at the Cloudflare edge, so the token is visible to the
  Worker. The Worker does not log or store it; keep Workers Logs off if you prefer.

## License

[MIT](LICENSE)
