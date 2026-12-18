# tg-api-proxy

[English](README.md) · **Русский**

Маленький [Cloudflare Worker](https://developers.cloudflare.com/workers/), который пересылает запросы в
[Telegram Bot API](https://core.telegram.org/bots/api). Бот, скрипт или мониторинг стучится в ваш воркер вместо
`api.telegram.org`. Пригодится там, где Telegram заблокирован сетью, а Cloudflare — нет.

```
ваш сервер ──► https://tg-api-proxy.<ваш-поддомен>.workers.dev/bot<TOKEN>/sendMessage
                       │  кромка Cloudflare
                       ▼
                https://api.telegram.org/bot<TOKEN>/sendMessage
```

- **Один файл, без зависимостей** — [`worker.js`](worker.js) короче 20 строк.
- **Прозрачный** — путь, параметры, метод, заголовки и тело уходят как есть; ответ Telegram возвращается без изменений.
- **Бесплатный** — с запасом укладывается в тариф Workers Free.

## Как работает

```js
export default {
  async fetch(request) {
    const url = new URL(request.url);
    url.hostname = 'api.telegram.org'; // тот же путь и параметры, другой хост
    url.protocol = 'https:';
    url.port = '';

    const headers = new Headers(request.headers);
    headers.delete('host'); // правильный Host поставит fetch()

    return fetch(url.toString(), {
      method: request.method,
      headers,
      body: ['GET', 'HEAD'].includes(request.method) ? undefined : request.body,
    });
  },
};
```

## Как пользоваться

Замените `https://api.telegram.org` на адрес воркера. Остальное не меняется.

```bash
curl -s "https://tg-api-proxy.<ваш-поддомен>.workers.dev/bot$BOT_TOKEN/sendMessage" \
  -d chat_id="$CHAT_ID" -d text="Привет из-за стены"
```

```python
import requests

API = "https://tg-api-proxy.<ваш-поддомен>.workers.dev"
requests.post(f"{API}/bot{token}/sendMessage", data={"chat_id": chat_id, "text": "Привет"})
```

Во многих программах адрес API настраивается:

| Программа | Настройка |
|---|---|
| Uptime Kuma | уведомление Telegram → *Telegram Server URL* |
| acme.sh | `TELEGRAM_BOT_URLBASE` |
| python-telegram-bot | `Application.builder().base_url(f"{API}/bot")` |
| aiogram | `TelegramAPIServer.from_base(API)` |

## Выкладка

Выберите **один** способ. Wrangler и GitHub Actions читают [`wrangler.toml`](wrangler.toml) — впишите туда свой
`account_id` (или удалите строку, и Wrangler спросит сам).

| | Как | Когда удобно |
|---|---|---|
| **1. Wrangler** | `npx wrangler deploy` со своей машины | первая выкладка, быстрая правка |
| **2. GitHub Actions** | push в `main` → workflow запускает `wrangler deploy` | способ этого репозитория |
| **3. Workers Builds** | Cloudflare сам забирает репозиторий при push | без секретов в GitHub |
| **4. Редактор в панели** | вставить `worker.js` в браузере | разово, без инструментов |

### 1. Wrangler (командная строка)

```bash
npm install
npx wrangler login     # один раз откроет браузер
npx wrangler deploy    # выведет адрес workers.dev
npx wrangler dev       # локальный запуск на http://localhost:8787
```

### 2. GitHub Actions (настроено здесь)

[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) выкладывает воркер при push в `main`, если изменились
`worker.js`, `wrangler.toml` или `package*.json`. Коммиты только с документацией воркер не трогают. Запустить
вручную: *Actions → Deploy to Cloudflare Workers → Run workflow*.

Один раз настроить:
1. Cloudflare → *My Profile → API Tokens → Create Token* → шаблон **Edit Cloudflare Workers**.
2. GitHub → *Settings → Secrets and variables → Actions* → секрет `CLOUDFLARE_API_TOKEN`.

### 3. Workers Builds (Git-интеграция Cloudflare)

Панель Cloudflare → *Workers & Pages* → ваш воркер → *Settings → Builds → Connect* → выбрать репозиторий.
Дальше Cloudflare сам собирает и выкладывает при каждом push. Не включайте вместе с GitHub Actions — выкладка
пойдёт дважды.

### 4. Редактор в панели

*Workers & Pages → Create* → воркер из шаблона *Hello World* → *Edit code* → вставить `worker.js` → *Deploy*.
Быстро, но код теперь живёт только в панели: следующая выкладка из Git его перезапишет.

## Что важно знать

- **Прокси открытый.** Кто узнал адрес, может слать через него со своим токеном бота, и эти вызовы съедают вашу
  квоту. Адрес своего воркера не публикуйте.
- **Квота.** Workers Free — 100 000 запросов в сутки на аккаунт (общие для всех воркеров), сброс в 00:00 UTC.
  Дальше воркер до сброса отвечает всем ошибкой 1027.
- **Не опрашивайте `getUpdates` через прокси.** Каждый опрос — запрос; забытый поллер съедает суточную квоту за
  часы. Прокси — для *отправки*. Получать обновления — вебхуком (Telegram сам стучится на ваш сервер) или опросом
  с машины, которой Telegram доступен напрямую.
- **Токен бота проходит через Cloudflare.** TLS заканчивается на кромке Cloudflare, воркер видит токен. Воркер его
  не пишет и не хранит; журналы Workers Logs можно не включать.

## Лицензия

[MIT](LICENSE)
