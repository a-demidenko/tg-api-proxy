<div align="center">

<img src="docs/images/banner.webp" alt="tg-api-proxy" width="100%">

基于 Cloudflare Workers 的 Telegram Bot API 透明代理。

[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/workers/)
[![Telegram Bot API](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

🇷🇺 [Русский](README.md) · 🇬🇧 [English](README.en.md) · 🇨🇳 **中文**

</div>

---

适用于无法直接访问 `api.telegram.org` 的主机。发往 Worker 的请求以相同的路径、参数、方法、请求头和请求体转发到
`api.telegram.org`，响应原样返回。

```
客户端 ──► https://tg-api-proxy.<your-subdomain>.workers.dev/bot<TOKEN>/sendMessage
       ──► https://api.telegram.org/bot<TOKEN>/sendMessage
```

## 使用

将 API 基础地址替换为 Worker 地址：

```bash
curl -sS "https://tg-api-proxy.<your-subdomain>.workers.dev/bot$BOT_TOKEN/sendMessage" \
  -d chat_id="$CHAT_ID" -d text="test"
```

| 客户端 | 设置 |
|---|---|
| python-telegram-bot | `Application.builder().base_url(f"{API}/bot")` |
| aiogram 3 | `AiohttpSession(api=TelegramAPIServer.from_base(API))` |
| Uptime Kuma | Telegram 通知 → *Telegram Server URL* |
| acme.sh | `TELEGRAM_BOT_URLBASE` |

## 代码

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

## 部署

### 1. Cloudflare 控制台

1. *Workers & Pages → Create* → *Hello World* → 名称 `tg-api-proxy` → *Deploy*。

   <img src="docs/images/dashboard-1-create.webp" width="720" alt="Create：Start with Hello World">
   <img src="docs/images/dashboard-2-hello-world.webp" width="720" alt="Worker 名称和 Deploy">

2. *Edit code* → 粘贴 [`worker.js`](worker.js) → *Deploy*。

   <img src="docs/images/dashboard-3-edit-code.webp" width="720" alt="Edit code 和 Deploy">

从 Git 部署会覆盖在控制台中所做的修改。

### 2. Wrangler

需要 Node.js 22+。在 [`wrangler.toml`](wrangler.toml) 中填写自己的 `account_id`，或删除该行。

```bash
git clone https://github.com/a-demidenko/tg-api-proxy.git
cd tg-api-proxy
npm ci
npx wrangler login
npx wrangler deploy
```

本地运行：`npx wrangler dev` → `http://localhost:8787`。

### 3. GitHub Actions

push 到 `main` 且 `worker.js`、`wrangler.toml`、`package.json` 或 `package-lock.json` 有改动时，
[`deploy.yml`](.github/workflows/deploy.yml) 执行 `wrangler deploy`。需要仓库 secret `CLOUDFLARE_API_TOKEN`
（令牌模板 **Edit Cloudflare Workers**）。手动运行：*Actions → Run workflow*。

Workers Builds（*Settings → Builds → Connect*）可替代 Actions；两者不要同时启用。

### 自有服务器

在可访问 `api.telegram.org` 的服务器上配置反向代理，效果相同：

```nginx
location / {
    proxy_pass https://api.telegram.org;
    proxy_set_header Host api.telegram.org;
    proxy_ssl_server_name on;
    client_max_body_size 50m;
}
```

## 限制

- 无鉴权：不要公开 Worker 地址。
- Workers 免费套餐：每个账户每天 100,000 次请求，UTC 00:00 重置；超出后返回错误 1027。
- 不要通过代理轮询 `getUpdates`：每次轮询都是一次请求。
- TLS 在 Cloudflare 终止，Worker 可以看到机器人 token。Worker 不保存 token。

## 许可证

[MIT](LICENSE)
