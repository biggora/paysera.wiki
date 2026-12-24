# API Reference

> Reviewed 2026-12-24 against @biggora/paysera 1.0.5.

`createPayseraClient(options)` returns a client with `orders`, `payments`, `refunds`, and `webhooks` resources.

Required options are `clientId` and `clientSecret`. Optional options are `baseUrl`, `tokenUrl`, `timeoutMs` (default `30000`), and `fetch` (defaults to `globalThis.fetch`; a custom implementation may be supplied). The client also exposes `getAccessToken()`, `clearAccessToken()`, and the typed low-level `request()` method.

See the README [API Reference](https://github.com/biggora/paysera#api-reference) and resource examples for the current public surface.
