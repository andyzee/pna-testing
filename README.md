# pna-testing

Мини-стенд для проверки политики **Private Network Access (PNA)** / `Permissions-Policy: local-network` у iframe.

## Что внутри

- `index.html` — страница-тестер: поле адреса, поле `allow`-политик, кнопка «Применить», вьюпорт для iframe.
- `docker-compose.yml` + `Caddfile` — Caddy, который раздаёт статику и отдаёт заголовок
  `Permissions-Policy: local-network=(self)` (без него делегировать политику в iframe нечего).
- `.env.example` — переключатель между «домен + HTTPS» и «просто порт 80».

## Запуск

```bash
# с доменом (HTTPS, полноценный PNA-тест):
echo "SITE_ADDRESS=pna.example.com" > .env
docker compose up -d

# по IP/localhost (без HTTPS):
docker compose up -d
```

Проверить заголовок:

```bash
curl -I https://pna.example.com    # ищем Permissions-Policy: local-network=(self)
```

## Важно

Делегирование `local-network` через `allow=` на iframe работает только когда
страница-родитель сама пришла с заголовком `Permissions-Policy: local-network=(self)`
**и** по HTTPS (secure context). Открытая с `file://` или по голому HTTP страница
полноценный PNA-тест не даст.

Док: https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy/local-network
