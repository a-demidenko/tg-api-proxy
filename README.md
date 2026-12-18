<div align="center">

# 🛰 tg-api-proxy

**Telegram Bot API через Cloudflare — в 17 строк**

Замените `api.telegram.org` на адрес воркера — и боты работают там, где Telegram заблокирован.

[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/workers/)
[![Telegram Bot API](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

🇷🇺 **Русский** · 🇬🇧 [English](README.en.md) · 🇨🇳 [中文](README.zh-CN.md)

</div>

---

```
ваш сервер ──►  https://tg-api-proxy.<your-subdomain>.workers.dev/bot<TOKEN>/sendMessage
                                   │  Cloudflare
                                   ▼
                 https://api.telegram.org/bot<TOKEN>/sendMessage
```

- 🌍 **Подойдёт любой сервер**, который доступен из вашей локации и стоит вне контура блокировок: обычный nginx с
  `proxy_pass` делает то же самое. Cloudflare удобен тем, что бесплатен и свой сервер не нужен.
- **Прозрачный** — путь, параметры, метод, заголовки и тело проходят как есть; ответ Telegram возвращается без изменений.
- **Крошечный** — один файл [`worker.js`](worker.js), без зависимостей.
- **Бесплатный** — с запасом укладывается в Workers Free.

<details>
<summary>Тот же прокси на своём сервере (nginx)</summary>

```nginx
server {
    listen 443 ssl;
    server_name tg.example.com;
    ssl_certificate     /etc/ssl/tg.example.com/fullchain.pem;
    ssl_certificate_key /etc/ssl/tg.example.com/privkey.pem;

    client_max_body_size 50m;            # файлы для sendDocument / sendPhoto

    location / {
        proxy_pass https://api.telegram.org;
        proxy_set_header Host api.telegram.org;
        proxy_ssl_server_name on;        # SNI для api.telegram.org
    }
}
```

</details>

## Как пользоваться

Меняете хост, остальное оставляете:

```bash
curl -sS "https://tg-api-proxy.<your-subdomain>.workers.dev/bot$BOT_TOKEN/sendMessage" \
  -d chat_id="$CHAT_ID" -d text="Привет из-за стены"
```

| Программа | Куда вписать адрес воркера |
|---|---|
| Python `requests` | `f"{API}/bot{token}/sendMessage"` |
| python-telegram-bot | `Application.builder().base_url(f"{API}/bot")` |
| aiogram 3 | `AiohttpSession(api=TelegramAPIServer.from_base(API))` |
| Uptime Kuma | уведомление Telegram → *Telegram Server URL* |
| acme.sh | `TELEGRAM_BOT_URLBASE` |

## Как устроен

```js
export default {
  async fetch(request) {
    const url = new URL(request.url);
    url.hostname = 'api.telegram.org'; // тот же путь и параметры, новый хост
    url.protocol = 'https:';
    url.port = '';

    const headers = new Headers(request.headers);
    headers.delete('host'); // правильный поставит fetch()

    return fetch(url.toString(), {
      method: request.method,
      headers,
      body: ['GET', 'HEAD'].includes(request.method) ? undefined : request.body,
    });
  },
};
```

## Выкладка — три способа

| | Как | Когда удобно |
|---|---|---|
| **1. Скопировать и вставить** | вставить код в панели Cloudflare | самый быстрый старт, без инструментов |
| **2. Wrangler** | одна команда со своей машины | работа из терминала |
| **3. GitHub Actions** | `git push` в `main` | обычная работа — способ этого репозитория |

### 1. Скопировать и вставить в панели

1. Cloudflare → *Workers & Pages → Create* → шаблон *Hello World* → имя `tg-api-proxy` → *Deploy*.

   <img src="docs/images/dashboard-1-create.webp" width="720" alt="Создание приложения: Start with Hello World">
   <img src="docs/images/dashboard-2-hello-world.webp" width="720" alt="Deploy Hello World: имя воркера и Deploy">

2. *Edit code* → заменить всё содержимым [`worker.js`](worker.js) → *Deploy*.

   <img src="docs/images/dashboard-3-edit-code.webp" width="720" alt="Edit code: вставить worker.js и Deploy">

3. Адрес — на странице воркера: `https://tg-api-proxy.<your-subdomain>.workers.dev`.

Обновить готовый воркер: открыть его → *Edit code* → вставить → *Deploy*. Следующая выкладка из Git правку в
панели перезапишет — перенесите её в репозиторий.

### 2. Wrangler

Нужен Node.js 22+. Сначала впишите свой `account_id` в [`wrangler.toml`](wrangler.toml) или удалите строку —
Wrangler спросит сам.

```bash
git clone https://github.com/a-demidenko/tg-api-proxy.git
cd tg-api-proxy
npm ci
npx wrangler login     # один раз, откроет браузер
npx wrangler deploy    # выведет адрес workers.dev
```

Локальный запуск: `npx wrangler dev` → `http://localhost:8787`.

### 3. GitHub Actions

[`deploy.yml`](.github/workflows/deploy.yml) запускает `wrangler deploy` при каждом push в `main`, который меняет
`worker.js`, `wrangler.toml`, `package.json` или `package-lock.json`. Коммиты только с документацией воркер не трогают.

Один раз настроить:
1. Cloudflare → *My Profile → API Tokens → Create Token* → шаблон **Edit Cloudflare Workers**.
2. GitHub → *Settings → Secrets and variables → Actions* → секрет `CLOUDFLARE_API_TOKEN`.

Дальше просто `git push`. Вручную: *Actions → Deploy to Cloudflare Workers → Run workflow*.

> [!TIP]
> Cloudflare умеет и сам забирать репозиторий: воркер → *Settings → Builds → Connect*. Это **замена** GitHub
> Actions, а не дополнение — иначе каждый push выкладывается дважды.

## Что важно знать

> [!WARNING]
> **Прокси открытый.** Кто узнал адрес, может слать через него со своим ботом, и эти вызовы съедают вашу квоту.
> Не публикуйте адрес.

- 📊 **Квота.** Workers Free — 100 000 запросов в сутки на аккаунт (на все воркеры вместе), сброс в 00:00 UTC.
  Дальше до сброса воркер отвечает ошибкой 1027.
- 🔁 **Не опрашивайте `getUpdates` через прокси.** Каждый опрос — запрос; забытый поллер сжигает суточную квоту за
  часы. Прокси — для отправки; получать обновления — вебхуком или с машины, которой Telegram доступен напрямую.
- 🔑 **Токен бота проходит через Cloudflare.** TLS-соединение завершается там, поэтому воркер видит токен. Он его
  не пишет и не хранит.

## Лицензия

[MIT](LICENSE)
