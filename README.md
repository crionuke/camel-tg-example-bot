# camel-tg-example-bot

[![CI build](https://github.com/crionuke/camel-tg-example-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/crionuke/camel-tg-example-bot/actions/workflows/ci.yml)

A Telegram bot on Quarkus and Apache Camel that shows the Telegram Payments API and Telegram Stars in
`camel-telegram`. I added these features to Apache Camel; this bot is their working example.

## My changes in Apache Camel

All merged into `apache/camel` and released in Camel 4.17.0 and 4.18.0:

- [CAMEL-22814](https://github.com/apache/camel/pull/20695): Telegram Bot Payments API (invoices, invoice links,
  shipping and pre-checkout queries).
- [CAMEL-22815](https://github.com/apache/camel/pull/20776): payments in Telegram Stars (XTR), star balance,
  star transactions and refunds.
- [SendChatAction](https://github.com/apache/camel/pull/20704) for the Telegram API.
- [CAMEL-22816](https://github.com/apache/camel/pull/20715): fix for messages without `chatId`.
- [Voice messages](https://github.com/apache/camel/pull/20606) in incoming messages and an
  [up-to-date user model](https://github.com/apache/camel/pull/20952).
- [CAMEL-22762](https://github.com/apache/camel/pull/20336) in `camel-aws-sqs`: `queueUrl` is set when the queue
  exists.

## What the bot does

On `/start`, the bot sends an inline menu. Each button calls one Bot API method through `camel-telegram`:

| Button | Bot API |
|---|---|
| Pay via provider | `sendInvoice` with a payment provider token, tips and shipping options |
| Pay via invoice link | `createInvoiceLink` |
| Pay by Telegram Stars | `sendInvoice` in XTR |
| Pay by Telegram Stars via invoice link | `createInvoiceLink` in XTR |
| Refund recent transaction | `getStarTransactions`, then `refundStarPayment` |
| Get star balance | `getMyStarBalance` |
| Get non-refunded transactions | `getStarTransactions` |

The bot also answers shipping and pre-checkout queries and logs successful and refunded payments.

## How it works

`TelegramRoutes` is one Camel route builder:

```
telegram:bots -> seda:processing (16 consumers) -> processor -> direct:send -> telegram:bots
```

The processor selects the action by the type of the incoming body: `IncomingMessage`, `IncomingCallbackQuery`,
`ShippingQuery` or `PreCheckoutQuery`.

## Run

Requirements: Java 21, a bot token from [@BotFather](https://t.me/BotFather) and a payment provider token. The app
does not start without both variables. Telegram Stars do not use the provider token.

```bash
export TG_AUTH_TOKEN=<bot token>
export TG_PAYMENT_TOKEN=<payment provider token>
./mvnw quarkus:dev
```

Then send `/start` to the bot.

## Stack

Java 21, Quarkus 3.39, Camel Quarkus (Camel 4.22), Lombok, Maven, GitHub Actions.

## License

[MIT](LICENSE).
