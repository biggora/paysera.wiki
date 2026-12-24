# FAQ

> Reviewed 2026-12-24 against @biggora/paysera 1.0.5.

## Which Node.js versions are supported?

Node.js 20 or newer.

## Does the SDK verify Paysera webhook signatures?

The SDK parses webhook events but does not guess a signature algorithm that is not documented by the upstream public contract. See the README [webhook notes](https://github.com/biggora/paysera#webhooks).

## How should NestJS receive webhook bodies?

Enable NestJS raw-body support before registering webhook routes, then pass `req.rawBody` to the webhook parser.
