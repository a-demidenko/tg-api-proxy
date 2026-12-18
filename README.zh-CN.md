<div align="center">

# 🛰 tg-api-proxy

**通过 Cloudflare 访问 Telegram Bot API —— 仅 17 行代码**

把 `api.telegram.org` 换成你的 Worker 地址，机器人在 Telegram 被封锁的网络中也能正常工作。

[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/workers/)
[![Telegram Bot API](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

🇷🇺 [Русский](README.md) · 🇬🇧 [English](README.en.md) · 🇨🇳 **中文**

</div>

---

```
你的服务器 ──►  https://tg-api-proxy.<your-subdomain>.workers.dev/bot<TOKEN>/sendMessage
                                   │  Cloudflare
                                   ▼
                 https://api.telegram.org/bot<TOKEN>/sendMessage
```

- 🌍 **任何服务器都可以**，只要你所在的网络能访问它，并且它位于封锁范围之外：普通的 nginx 配合
  `proxy_pass` 就能做到同样的事。Cloudflare 的优点是免费，而且不需要自己的服务器。
- **透明** —— 路径、参数、方法、请求头和请求体原样转发；Telegram 的响应原样返回。
- **极小** —— 只有一个文件 [`worker.js`](worker.js)，没有依赖。
- **免费** —— Workers 免费套餐绰绰有余。

<details>
<summary>在自己的服务器上搭建同样的代理（nginx）</summary>

```nginx
server {
    listen 443 ssl;
    server_name tg.example.com;
    ssl_certificate     /etc/ssl/tg.example.com/fullchain.pem;
    ssl_certificate_key /etc/ssl/tg.example.com/privkey.pem;

    client_max_body_size 50m;            # sendDocument / sendPhoto 的上传文件

    location / {
        proxy_pass https://api.telegram.org;
        proxy_set_header Host api.telegram.org;
        proxy_ssl_server_name on;        # api.telegram.org 的 SNI
    }
}
```

</details>

## 使用方法

只换主机名，其余保持不变：

```bash
curl -sS "https://tg-api-proxy.<your-subdomain>.workers.dev/bot$BOT_TOKEN/sendMessage" \
  -d chat_id="$CHAT_ID" -d text="你好，来自墙的另一边"
```

| 工具 | Worker 地址填在哪里 |
|---|---|
| Python `requests` | `f"{API}/bot{token}/sendMessage"` |
| python-telegram-bot | `Application.builder().base_url(f"{API}/bot")` |
| aiogram 3 | `AiohttpSession(api=TelegramAPIServer.from_base(API))` |
| Uptime Kuma | Telegram 通知 → *Telegram Server URL* |
| acme.sh | `TELEGRAM_BOT_URLBASE` |

## 工作原理

```js
export default {
  async fetch(request) {
    const url = new URL(request.url);
    url.hostname = 'api.telegram.org'; // 路径和参数不变，只换主机
    url.protocol = 'https:';
    url.port = '';

    const headers = new Headers(request.headers);
    headers.delete('host'); // 正确的 Host 由 fetch() 设置

    return fetch(url.toString(), {
      method: request.method,
      headers,
      body: ['GET', 'HEAD'].includes(request.method) ? undefined : request.body,
    });
  },
};
```

## 部署 —— 三种方式

| | 怎么做 | 适合 |
|---|---|---|
| **1. 复制粘贴** | 在 Cloudflare 控制台粘贴代码 | 最快上手，无需任何工具 |
| **2. Wrangler** | 在本机运行一条命令 | 习惯用终端 |
| **3. GitHub Actions** | `git push` 到 `main` | 日常修改 —— 本仓库的默认方式 |

### 1. 在控制台复制粘贴

1. Cloudflare → *Workers & Pages → Create* → *Hello World* 模板 → 名称 `tg-api-proxy` → *Deploy*。

   <img src="docs/images/dashboard-1-create.webp" width="720" alt="创建应用：Start with Hello World">
   <img src="docs/images/dashboard-2-hello-world.webp" width="720" alt="Deploy Hello World：Worker 名称和 Deploy">

2. *Edit code* → 用 [`worker.js`](worker.js) 替换全部内容 → *Deploy*。

   <img src="docs/images/dashboard-3-edit-code.webp" width="720" alt="Edit code：粘贴 worker.js 并 Deploy">

3. 地址显示在 Worker 页面上：`https://tg-api-proxy.<your-subdomain>.workers.dev`。

更新已有的 Worker：打开它 → *Edit code* → 粘贴 → *Deploy*。之后从 Git 部署会覆盖控制台里的修改 —— 请把修改同步回仓库。

### 2. Wrangler

需要 Node.js 22+。先在 [`wrangler.toml`](wrangler.toml) 中填入你自己的 `account_id`，或删除这一行，Wrangler 会自动询问。

```bash
git clone https://github.com/a-demidenko/tg-api-proxy.git
cd tg-api-proxy
npm ci
npx wrangler login     # 只需一次，会打开浏览器
npx wrangler deploy    # 输出 workers.dev 地址
```

本地运行：`npx wrangler dev` → `http://localhost:8787`。

### 3. GitHub Actions

每次 push 到 `main` 且修改了 `worker.js`、`wrangler.toml`、`package.json` 或 `package-lock.json` 时，
[`deploy.yml`](.github/workflows/deploy.yml) 会运行 `wrangler deploy`。只改文档的提交不会触发部署。

一次性设置：
1. Cloudflare → *My Profile → API Tokens → Create Token* → 模板 **Edit Cloudflare Workers**。
2. GitHub → *Settings → Secrets and variables → Actions* → 新建 secret `CLOUDFLARE_API_TOKEN`。

之后只需 `git push`。手动运行：*Actions → Deploy to Cloudflare Workers → Run workflow*。

> [!TIP]
> Cloudflare 也可以直接拉取仓库：Worker → *Settings → Builds → Connect*。它是 GitHub Actions 的**替代**，
> 不要同时使用 —— 否则每次 push 会部署两次。

## 注意事项

> [!WARNING]
> **代理是公开的。** 任何知道地址的人都能用自己的机器人通过它发送请求，这些调用会消耗你的配额。
> 不要公开你的地址。

- 📊 **配额。** Workers 免费套餐每个账户每天 100,000 次请求（所有 Worker 共享），UTC 00:00 重置。
  超出后，直到重置前 Worker 都会返回错误 1027。
- 🔁 **不要通过代理长轮询 `getUpdates`。** 每次轮询都是一次请求；被遗忘的轮询程序几小时就能耗尽每日配额。
  代理用于发送；接收更新请用 webhook，或在能直连 Telegram 的机器上轮询。
- 🔑 **机器人 token 会经过 Cloudflare。** TLS 连接在 Cloudflare 终止，因此 Worker 能看到 token。
  它不会记录或保存 token。

## 许可证

[MIT](LICENSE)
