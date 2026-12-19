<div align="center">

<img src="docs/images/banner.webp" alt="tg-api-proxy" width="100%">

Прозрачный прокси к Telegram Bot API на Cloudflare Workers.

[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/workers/)
[![Telegram Bot API](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

🇷🇺 **Русский** · 🇬🇧 [English](README.en.md) · 🇨🇳 [中文](README.zh-CN.md)

</div>

---

Для хостов без прямого доступа к `api.telegram.org`. Запрос к воркеру уходит в `api.telegram.org` с тем же путём,
параметрами, методом, заголовками и телом; ответ возвращается без изменений.

```
клиент ──► https://tg-api-proxy.<your-subdomain>.workers.dev/bot<TOKEN>/sendMessage
       ──► https://api.telegram.org/bot<TOKEN>/sendMessage
```

## Использование

Заменить базовый адрес API на адрес воркера:

```bash
curl -sS "https://tg-api-proxy.<your-subdomain>.workers.dev/bot$BOT_TOKEN/sendMessage" \
  -d chat_id="$CHAT_ID" -d text="test"
```

| Клиент | Параметр |
|---|---|
| python-telegram-bot | `Application.builder().base_url(f"{API}/bot")` |
| aiogram 3 | `AiohttpSession(api=TelegramAPIServer.from_base(API))` |
| Uptime Kuma | уведомление Telegram → *Telegram Server URL* |
| acme.sh | `TELEGRAM_BOT_URLBASE` |

## Код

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

## Выкладка

### 1. Панель Cloudflare

1. *Workers & Pages → Create* → *Hello World* → имя `tg-api-proxy` → *Deploy*.

   <img src="docs/images/dashboard-1-create.webp" width="720" alt="Create: Start with Hello World">
   <img src="docs/images/dashboard-2-hello-world.webp" width="720" alt="Имя воркера и Deploy">

2. *Edit code* → вставить [`worker.js`](worker.js) → *Deploy*.

   <img src="docs/images/dashboard-3-edit-code.webp" width="720" alt="Edit code и Deploy">

Выкладка из Git перезаписывает правки, сделанные в панели.

### 2. Wrangler

Node.js 22+. `account_id` в [`wrangler.toml`](wrangler.toml) — свой или удалить строку.

```bash
git clone https://github.com/a-demidenko/tg-api-proxy.git
cd tg-api-proxy
npm ci
npx wrangler login
npx wrangler deploy
```

Локально: `npx wrangler dev` → `http://localhost:8787`.

### 3. GitHub Actions

[`deploy.yml`](.github/workflows/deploy.yml) выполняет `wrangler deploy` при push в `main`, если изменены `worker.js`,
`wrangler.toml`, `package.json` или `package-lock.json`. Нужен секрет репозитория `CLOUDFLARE_API_TOKEN`
(шаблон токена **Edit Cloudflare Workers**). Ручной запуск: *Actions → Run workflow*.

Workers Builds (*Settings → Builds → Connect*) — альтернатива Actions; вместе не включать.

### Свой сервер

Тот же результат даёт reverse proxy на сервере с доступом к `api.telegram.org`:

```nginx
location / {
    proxy_pass https://api.telegram.org;
    proxy_set_header Host api.telegram.org;
    proxy_ssl_server_name on;
    client_max_body_size 50m;
}
```

## Ограничения

- Авторизации нет: адрес воркера не публикуйте.
- Workers Free: 100 000 запросов в сутки на аккаунт, сброс в 00:00 UTC; сверх лимита — ошибка 1027.
- `getUpdates` через прокси не опрашивайте: каждый опрос — запрос.
- TLS завершается в Cloudflare, токен бота виден воркеру. Воркер его не сохраняет.

## Лицензия

[MIT](LICENSE)
