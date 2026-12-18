<div align="center">

# 🛰 tg-api-proxy

**Telegram Bot API through Cloudflare — in 17 lines**

Swap `api.telegram.org` for your Worker URL and your bots keep working where Telegram is blocked.

[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/workers/)
[![Telegram Bot API](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

🇷🇺 [Русский](README.md) · 🇬🇧 **English** · 🇨🇳 [中文](README.zh-CN.md)

</div>

---

```
your server ──►  https://tg-api-proxy.<your-subdomain>.workers.dev/bot<TOKEN>/sendMessage
                                   │  Cloudflare
                                   ▼
                 https://api.telegram.org/bot<TOKEN>/sendMessage
```

- 🌍 **Any server works** if it is reachable from your location and sits outside the blocking perimeter: plain nginx
  with `proxy_pass` does the same job. Cloudflare is just the easy option — free, and no server of your own.
- **Transparent** — path, query, method, headers and body go through untouched; Telegram's reply comes back as is.
- **Tiny** — one file, [`worker.js`](worker.js), no dependencies.
- **Free** — fits easily into Workers Free.

<details>
<summary>The same proxy on your own server (nginx)</summary>

```nginx
server {
    listen 443 ssl;
    server_name tg.example.com;
    ssl_certificate     /etc/ssl/tg.example.com/fullchain.pem;
    ssl_certificate_key /etc/ssl/tg.example.com/privkey.pem;

    client_max_body_size 50m;            # uploads for sendDocument / sendPhoto

    location / {
        proxy_pass https://api.telegram.org;
        proxy_set_header Host api.telegram.org;
        proxy_ssl_server_name on;        # SNI for api.telegram.org
    }
}
```

</details>

## Use it

Replace the host, keep everything else:

```bash
curl -sS "https://tg-api-proxy.<your-subdomain>.workers.dev/bot$BOT_TOKEN/sendMessage" \
  -d chat_id="$CHAT_ID" -d text="Hello from behind the wall"
```

| Tool | Where to put the Worker URL |
|---|---|
| Python `requests` | `f"{API}/bot{token}/sendMessage"` |
| python-telegram-bot | `Application.builder().base_url(f"{API}/bot")` |
| aiogram 3 | `AiohttpSession(api=TelegramAPIServer.from_base(API))` |
| Uptime Kuma | Telegram notification → *Telegram Server URL* |
| acme.sh | `TELEGRAM_BOT_URLBASE` |

## How it works

```js
export default {
  async fetch(request) {
    const url = new URL(request.url);
    url.hostname = 'api.telegram.org'; // same path and query, new host
    url.protocol = 'https:';
    url.port = '';

    const headers = new Headers(request.headers);
    headers.delete('host'); // fetch() sets the right one

    return fetch(url.toString(), {
      method: request.method,
      headers,
      body: ['GET', 'HEAD'].includes(request.method) ? undefined : request.body,
    });
  },
};
```

## Deploy — three ways

| | How | Good for |
|---|---|---|
| **1. Copy & paste** | paste the code in the Cloudflare dashboard | the fastest start, no tools at all |
| **2. Wrangler** | one command from your machine | working from a terminal |
| **3. GitHub Actions** | `git push` to `main` | everyday changes — this repo's default |

### 1. Copy & paste in the dashboard

1. Cloudflare → *Workers & Pages → Create* → *Hello World* template → name it `tg-api-proxy` → *Deploy*.

   <img src="docs/images/dashboard-1-create.webp" width="720" alt="Create an app: Start with Hello World">
   <img src="docs/images/dashboard-2-hello-world.webp" width="720" alt="Deploy Hello World: Worker name and Deploy">

2. *Edit code* → replace everything with [`worker.js`](worker.js) → *Deploy*.

   <img src="docs/images/dashboard-3-edit-code.webp" width="720" alt="Edit code: paste worker.js and Deploy">

3. Your URL is on the Worker page: `https://tg-api-proxy.<your-subdomain>.workers.dev`.

To update an existing Worker: open it → *Edit code* → paste → *Deploy*. A later deploy from Git overwrites
dashboard edits — copy the change back into the repository.

### 2. Wrangler

Needs Node.js 22+. Set your own `account_id` in [`wrangler.toml`](wrangler.toml) first, or delete the line and
Wrangler will ask.

```bash
git clone https://github.com/a-demidenko/tg-api-proxy.git
cd tg-api-proxy
npm ci
npx wrangler login     # once, opens a browser
npx wrangler deploy    # prints your workers.dev URL
```

Local run: `npx wrangler dev` → `http://localhost:8787`.

### 3. GitHub Actions

[`deploy.yml`](.github/workflows/deploy.yml) runs `wrangler deploy` on every push to `main` that changes
`worker.js`, `wrangler.toml`, `package.json` or `package-lock.json`. Docs-only commits do not redeploy.

One-time setup:
1. Cloudflare → *My Profile → API Tokens → Create Token* → template **Edit Cloudflare Workers**.
2. GitHub → *Settings → Secrets and variables → Actions* → new secret `CLOUDFLARE_API_TOKEN`.

Then just `git push`. Manual run: *Actions → Deploy to Cloudflare Workers → Run workflow*.

> [!TIP]
> Cloudflare can also pull the repository itself: Worker → *Settings → Builds → Connect*. Use it **instead of**
> GitHub Actions, not together — otherwise every push deploys twice.

## Good to know

> [!WARNING]
> **The proxy is open.** Anyone who learns the URL can use it with their own bot, and their calls count against
> your quota. Keep the URL private.

- 📊 **Quota.** Workers Free gives 100,000 requests per day per account (all Workers together), reset at
  00:00 UTC. After that the Worker answers error 1027 until the reset.
- 🔁 **Don't long-poll `getUpdates` through it.** Every poll is a request — a forgotten poller burns the daily quota
  in hours. Use the proxy for sending; receive updates with a webhook or from a machine that reaches Telegram
  directly.
- 🔑 **Your bot token passes through Cloudflare.** TLS ends there, so the Worker sees it. It does not log or store
  it.

## License

[MIT](LICENSE)
