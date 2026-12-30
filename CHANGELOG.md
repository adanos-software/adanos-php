# Changelog

All notable changes to `adanos/adanos-php`.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
Versioning: [Semantic Versioning](https://semver.org/spec/v2.0.0.html)

## [Unreleased]

### Deprecated

- `days`. Use `from` and `to` instead. `days` works until API 2.0.0 and now reports `E_USER_DEPRECATED`.

## [1.4.2] - 2026-12-30

### API 1.60.1 compatibility

- Document how X, News and Polymarket resolve listing aliases. Comparing `GOOG` and `GOOGL` uses two of the ten distinct spellings and returns one company row. Case variants count once.
- Clarify ticker validation and lookup errors. On these three services, use `BRK` for Berkshire. `BRK.B` returns HTTP 422, an unknown ticker returns 404 on detail requests, and a temporary lookup failure returns 503.
- The SDK still sends the supplied symbols and returns the API response as an array. This patch updates documentation and regression tests.

## [1.4.1] - 2026-12-22

- Document and test the News and Polymarket detail `type` field.
- Cover country-qualified listings and canonical ticker responses on API 1.58.2.

## [1.4.0] - 2026-12-06

- Add daily subreddit history for Reddit Stocks and Reddit Crypto.
- Document the preferred Reddit Crypto `active_symbols` field and its deprecated `active_tickers` alias.

## [1.3.1] - 2026-11-16

### Changed
- Document API `1.55.0` Polymarket Instrument Graph keys, ticker migration, and lookup errors.
- Verify exchange-qualified Graph keys, nullable metrics, and 404/422/503 responses in client tests.

## [1.3.0] - 2026-10-13

### Added
- Optional company `target` for direct sentiment analysis.

### Changed
- Synced SDK coverage and documentation with Adanos Market Sentiment API `1.54.0`.
- Defaulted API requests to `api.adanos.com`; explicit legacy and custom hosts remain supported.
- Documented nullable raw model scores, exchange-qualified News tickers, and signed raw Crypto mention upvotes.

## [1.2.0] - 2026-08-09

### Changed
- Synced response and error-contract coverage with Adanos Market Sentiment API `1.49.0`.
- Documented Polymarket ticker `pulse`, daily bullish/bearish percentages, nullable `unique_traders`, and stable UTC-day `trend_history` semantics.

## [1.1.0] - 2026-06-23

### Changed
- Synced PHP SDK test coverage with Adanos Market Sentiment API `1.44.0`.
- Documented and asserted the Polymarket `/stats` contract using `traded_tickers_today` instead of removed `unique_tickers_today`.

## [1.0.0] - 2026-06-16

### Added
- Initial PHP SDK for Adanos Market Sentiment API `1.41.3`.
- Added `AdanosClient` with Reddit Stocks, News Stocks, X/Twitter Stocks,
  Polymarket Stocks, Reddit Crypto, Direct Finance Sentiment, and root health
  namespaces.
- Added `StockSentimentClient` compatibility alias.
- Added `ApiException` with status, detail, decoded payload, and response
  headers.
- Added PHPUnit, PHPStan, PSR-12 linting, GitHub Actions CI, and optional live
  smoke tests.
