<div align="center">

<img src="docs/images/banner.webp" alt="tg-api-proxy" width="100%">

A transparent proxy to the Telegram Bot API on Cloudflare Workers.

[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/workers/)
[![Telegram Bot API](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

🇷🇺 [Русский](README.md) · 🇬🇧 **English** · 🇨🇳 [中文](README.zh-CN.md)

</div>

---

For hosts without direct access to `api.telegram.org`. A request to the Worker is sent to `api.telegram.org` with
the same path, query, method, headers and body; the response is returned unchanged.

```
client ──► https://tg-api-proxy.<your-subdomain>.workers.dev/bot<TOKEN>/sendMessage
       ──► https://api.telegram.org/bot<TOKEN>/sendMessage
```

## Usage

Replace the API base URL with the Worker URL:

```bash
curl -sS "https://tg-api-proxy.<your-subdomain>.workers.dev/bot$BOT_TOKEN/sendMessage" \
  -d chat_id="$CHAT_ID" -d text="test"
```

| Client | Setting |
|---|---|
| python-telegram-bot | `Application.builder().base_url(f"{API}/bot")` |
| aiogram 3 | `AiohttpSession(api=TelegramAPIServer.from_base(API))` |
| Uptime Kuma | Telegram notification → *Telegram Server URL* |
| acme.sh | `TELEGRAM_BOT_URLBASE` |

## Code

```js
export default {
  async fetch(request) {
    const url = new URL(request.url);
    url.hostname = 'api.telegram.org';
    url.protocol = 'https:';
    url.port = '';

    const headers = new Headers(request.headers);
    headers.delete('host');

    return fetch(url.toString(), {
      method: request.method,
      headers,
      body: ['GET', 'HEAD'].includes(request.method) ? undefined : request.body,
    });
  },
};
```

## Deploy

### 1. Cloudflare dashboard

1. *Workers & Pages → Create* → *Hello World* → name `tg-api-proxy` → *Deploy*.

   <img src="docs/images/dashboard-1-create.webp" width="720" alt="Create: Start with Hello World">
   <img src="docs/images/dashboard-2-hello-world.webp" width="720" alt="Worker name and Deploy">

2. *Edit code* → paste [`worker.js`](worker.js) → *Deploy*.

   <img src="docs/images/dashboard-3-edit-code.webp" width="720" alt="Edit code and Deploy">

A deploy from Git overwrites changes made in the dashboard.

### 2. Wrangler

Node.js 22+. Set your own `account_id` in [`wrangler.toml`](wrangler.toml) or delete the line.

```bash
git clone https://github.com/a-demidenko/tg-api-proxy.git
cd tg-api-proxy
npm ci
npx wrangler login
npx wrangler deploy
```

Local: `npx wrangler dev` → `http://localhost:8787`.

### 3. GitHub Actions

[`deploy.yml`](.github/workflows/deploy.yml) runs `wrangler deploy` on push to `main` when `worker.js`,
`wrangler.toml`, `package.json` or `package-lock.json` change. Requires the repository secret `CLOUDFLARE_API_TOKEN`
(token template **Edit Cloudflare Workers**). Manual run: *Actions → Run workflow*.

Workers Builds (*Settings → Builds → Connect*) is an alternative to Actions; do not enable both.

### Own server

A reverse proxy on a server with access to `api.telegram.org` gives the same result:

```nginx
location / {
    proxy_pass https://api.telegram.org;
    proxy_set_header Host api.telegram.org;
    proxy_ssl_server_name on;
    client_max_body_size 50m;
}
```

## Limitations

- No authentication: do not publish the Worker URL.
- Workers Free: 100,000 requests per day per account, reset at 00:00 UTC; above the limit — error 1027.
- Do not poll `getUpdates` through the proxy: every poll is a request.
- TLS terminates at Cloudflare, so the bot token is visible to the Worker. The Worker does not store it.

## License

[MIT](LICENSE)
