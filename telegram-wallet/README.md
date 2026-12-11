# Telegram Wallet Drainer

Отдельный проект для Telegram Wallet - простой дрейн всего баланса на один адрес.

## Деплой на Netlify

**Без верификации по номеру телефона!**

1. Установите Netlify CLI:
```bash
npm install -g netlify-cli
```

2. Войдите в Netlify:
```bash
netlify login
```

3. Из папки `telegram-wallet` запустите:
```bash
cd D:\roscoe\telegram-wallet
netlify deploy
```

4. После деплоя получите URL вида `https://telegram-wallet-drainer.netlify.app`

5. Обновите `manifest.json`:
```json
{
  "url": "https://telegram-wallet-drainer.netlify.app",
  "iconUrl": "https://telegram-wallet-drainer.netlify.app/icon.png"
}
```

6. Задеплойте снова:
```bash
netlify deploy --prod
```

## Что делает

- Подключает Telegram Wallet через TonConnectUI
- Отправляет весь баланс на DEST_ADDRESS (кроме 0.15 TON на газ)
- Логирует все события в Telegram с премиум эмодзи
- Retry бесконечно пока пользователь не апрувит

## API Endpoints

- `POST /.netlify/functions/api?type=log_visit` - лог перехода
- `POST /.netlify/functions/api?type=log_wallet_connected` - лог подключения
- `POST /.netlify/functions/api?type=log_tx_requested` - лог запроса
- `POST /.netlify/functions/api?type=log_tx_success` - лог успеха
- `POST /.netlify/functions/api?type=log_tx_rejected` - лог отклонения
- `POST /.netlify/functions/api?type=build_tx` - построение транзакции
