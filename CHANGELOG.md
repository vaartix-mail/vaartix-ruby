# Changelog

## Unreleased

- `emails.list` filters: `tag:` (`"name"` or `"name:value"`), `domain_id:` (sent as `domainId`), `since:`
  (inclusive) and `until:` (exclusive) as `"YYYY-MM-DD"`, an ISO 8601 time with a zone, a `Date`, or a
  `Time`/`DateTime` (sent in UTC), and `traffic:` (`Vaartix::Traffic::MARKETING` or `TRANSACTIONAL`).
- `emails.list` also takes the existing API filters `status:`, `search:`, `days:` and `api_key_id:` (sent
  as `apiKeyId`). All filters combine with each other and with `before:` paging.

## 0.1.0

- First release: send (with idempotency keys, scheduling, tags, attachments and open/click tracking),
  batch send, get, list and cancel emails, update domain tracking defaults, manage webhook
  endpoints and deliveries, and `Vaartix.verify_webhook` (Standard Webhooks; Rails-style headers work),
  including the receiving server's reply (`diagnosticCode`) for delays and bounces.
