# adanos/adanos-php

PHP SDK for the [Adanos Market Sentiment API](https://adanos.com/docs).

This SDK targets API `1.60.1`.

## Install

```bash
composer require adanos/adanos-php
```

## Quick Start

```php
<?php

use Adanos\AdanosClient;

$client = new AdanosClient(apiKey: 'sk_live_...');

$trending = $client->reddit->trending(['limit' => 10]);
$tsla = $client->reddit->stock('TSLA');
$health = $client->health();

echo $trending[0]['ticker'] . PHP_EOL;
echo $tsla['buzz_score'] . PHP_EOL;
echo $health['status'] . PHP_EOL;
```

## Namespaces

- `$client->reddit` for Reddit Stocks at `/reddit/stocks/v1`
- `$client->news` for News Stocks at `/news/stocks/v1`
- `$client->x` for X/Twitter Stocks at `/x/stocks/v1`
- `$client->polymarket` for Polymarket Stocks at `/polymarket/stocks/v1`
- `$client->crypto` for Reddit Crypto at `/reddit/crypto/v1`
- `$client->redditCrypto` as an alias for `$client->crypto`
- `$client->sentiment` for direct Finance Sentiment at `/sentiment/v1`
- `$client->health()` for aggregate API health

## Reddit subreddit history

Each result represents one asset in one subreddit on one UTC day. Pass up to 25 comma-separated subreddit names. Use `limit` and `offset` to page through rows ordered by date, subreddit and asset. History before the first available UTC day returns HTTP 422.

```php
$options = ['from' => '2026-12-05', 'to' => '2026-12-05', 'limit' => 10];
$stocks = $client->reddit->trendingSubredditTickers($options + ['subreddits' => 'wallstreetbets']);
$tokens = $client->crypto->trendingSubredditTokens($options + ['subreddits' => 'cryptocurrency']);
```

## API 1.60.1 compatibility

X, News and Polymarket now use the same ticker for a company. A listing such as `GOOG` can return `GOOGL`. Use the response's `ticker` for later requests. Search also finds former symbols such as `BK` for `BNY` and lists the current holder first. News and Polymarket stock details also include `type` (`stock` or `etf`).

- Use `BRK` for Berkshire on these three services. Share classes such as `BRK.B` return HTTP 422. Reddit Stocks still accepts share classes.
- Listings work with or without a [country suffix](https://adanos.com/ticker-database/country-suffixes/), for example `SAP.DE`. Unknown or ambiguous symbols return 404 on detail and mentions. A temporary lookup failure returns 503.
- Compare allows ten distinct spellings, ignoring case. `GOOG` and `goog` count once. `GOOG` and `GOOGL` count twice and share one result. Match rows by ticker.
- Send `TSLA` or `BTC` without a `$`. The SDK passes symbols through. A `$` anywhere in a ticker or token path returns 422. Compare gives that entry a zero-activity row. Search still ignores `$`.

If you stored X tickers before API 1.60, search by company name to refresh them. For example, Airbus now uses `AIR.PA`. Refresh saved X history after the recount. Market Buzz now estimates the rest of the current UTC day from comparable weekdays or weekend days.

## API 1.57.0 behavior

API 1.57.0 reports Buzz independently of sentiment. Compare Buzz within the same API version. Stored daily values can still use the earlier formula. Trending without qualifying rows returns an empty list. A null sentiment score or share means the API has no rating for that result. News can also return null scores and labels for individual mentions. Health counters can be null. X exposes `unique_authors` on trending, detail and compare. On Reddit Crypto `/market-sentiment`, read `active_symbols` for the number of active symbols. The deprecated `active_tickers` alias stays in the response with the same value.

Search accepts 1 to 100 characters and matches single characters against exact symbols only. The maximum pagination offset is 2,147,483,647. Raw mentions return HTTP 404 for unsupported Reddit or X assets. For temporary lookup failures, handle HTTP 503.

## Examples

### Reddit Stocks

```php
$trending = $client->reddit->trending(['limit' => 10]);
$sectors = $client->reddit->trendingSectors(['limit' => 10]);
$countries = $client->reddit->trendingCountries(['limit' => 10]);
$tsla = $client->reddit->stock('TSLA', ['from' => '2026-06-01', 'to' => '2026-06-07']);
$mentions = $client->reddit->mentions('TSLA', ['limit' => 10, 'includeInherited' => true]);
$explanation = $client->reddit->explain('TSLA');
$results = $client->reddit->search('Tesla', ['limit' => 10]);
$comparison = $client->reddit->compare(['TSLA', 'AAPL', 'MSFT']);
$market = $client->reddit->marketSentiment();
$stats = $client->reddit->stats();
$health = $client->reddit->health();
```

### News

```php
$trending = $client->news->trending(['source' => 'reuters']);
$sectors = $client->news->trendingSectors(['source' => 'reuters']);
$countries = $client->news->trendingCountries(['source' => 'reuters']);
$nvda = $client->news->stock('NVDA');
$explanation = $client->news->explain('NVDA');
$results = $client->news->search('Nvidia', ['limit' => 10]);
$comparison = $client->news->compare(['NVDA', 'AAPL']);
$market = $client->news->marketSentiment();
$sap = $client->news->stock('SAP.DE');
```

News accepts country-qualified symbols such as `SAP.DE`. Use the ticker returned
by search or trending when calling stock, mentions, explain, or compare.

### X/Twitter

```php
$trending = $client->x->trending(['limit' => 20]);
$nvda = $client->x->stock('NVDA');
$mentions = $client->x->mentions('NVDA', ['limit' => 10]);
$comparison = $client->x->compare(['GOOG', 'GOOGL']); // One row under GOOGL.
$market = $client->x->marketSentiment();
```

### Polymarket

```php
$trending = $client->polymarket->trending(['limit' => 20, 'type' => 'stock']);
$aapl = $client->polymarket->stock('AAPL');
$results = $client->polymarket->search('Apple', ['limit' => 10]);
$comparison = $client->polymarket->compare(['AAPL', 'TSLA']);
$market = $client->polymarket->marketSentiment();
```

Polymarket gives ETFs separate keys. Check `buzz_score` and raw `strike_price` for `null` before doing arithmetic.

Polymarket stock responses can include a `pulse` block with a compact current interpretation and data-quality evidence. `unique_traders` can be `null` when retained wallet-level trades do not fully cover the requested window. Daily trend items expose `bullish_pct` and `bearish_pct`.

Across platforms, every `trend_history` value represents its own UTC calendar day. The final value for a live window describes the current partial UTC day and is not expected to equal the top-level period `buzz_score`.

### Reddit Crypto

```php
$trending = $client->crypto->trending(['limit' => 20]);
$btc = $client->crypto->token('BTC');
$mentions = $client->crypto->mentions('BTC', [
    'from' => '2026-06-01',
    'to' => '2026-06-07',
    'limit' => 10,
    'includeInherited' => true,
]);
$results = $client->crypto->search('bitcoin', ['limit' => 10]);
$comparison = $client->crypto->compare(['BTC', 'ETH']);
$market = $client->crypto->marketSentiment();
```

Raw Crypto mention `upvotes` can be negative. Mention timestamps remain ISO 8601
UTC strings in the returned arrays.

### Direct Finance Sentiment

`/sentiment/v1/analyze` requires a Professional account.

```php
$analysis = $client->sentiment->analyze('TSLA looks like a short squeeze setup');
$apple = $client->sentiment->analyze('Goldman Sachs cuts Apple price target', target: 'Apple');

echo $analysis['sentiment_label'] . PHP_EOL;
echo $analysis['sentiment_score'] . PHP_EOL;
```

The optional `target` selects the company to judge, by name or ticker. A company
name that appears in the text works best. Calls without a target still send only
`text`.

Responses are decoded arrays. `components.model_score` is a raw model score or
`null`; `sentiment_score` is the calibrated score. Engine 5.5 deprecates the older
VADER, RoBERTa, emoji, and phrase component fields but keeps them for compatibility.

## Period Options

Use `from` and `to` as inclusive UTC dates for reproducible windows:

```php
$client->reddit->trending([
    'from' => '2026-06-01',
    'to' => '2026-06-07',
    'limit' => 10,
]);
```

`days` is deprecated and works until API 2.0.0. The SDK reports it as
`E_USER_DEPRECATED`. Do not send it together with `from`.

## Configuration

```php
$client = new AdanosClient(
    apiKey: 'sk_live_...',
    baseUrl: 'https://api.adanos.com',
    timeout: 60.0,
);
```

The default API host is `https://api.adanos.com`. Explicit custom URLs and the
fully supported legacy host `https://api.adanos.org` remain available through
`baseUrl`.

## Errors

Non-2xx responses throw `Adanos\Exception\ApiException`.

```php
use Adanos\Exception\ApiException;

try {
    $client->sentiment->analyze('TSLA');
} catch (ApiException $exception) {
    echo $exception->getStatusCode();
    echo $exception->getDetail();
    $payload = $exception->getPayload();
    $headers = $exception->getHeaders();
}
```

## Compatibility Alias

`StockSentimentClient` extends `AdanosClient` for compatibility with older SDK
naming.

```php
use Adanos\StockSentimentClient;

$client = new StockSentimentClient(apiKey: 'sk_live_...');
```

## Development

```bash
composer install
composer check
```

Live smoke tests are skipped unless `ADANOS_API_KEY` is present:

```bash
ADANOS_API_KEY=sk_live_... vendor/bin/phpunit --filter LiveSmokeTest
```

The Professional-only direct sentiment smoke test also requires:

```bash
ADANOS_API_KEY=sk_live_... ADANOS_LIVE_SENTIMENT=1 vendor/bin/phpunit --filter LiveSmokeTest
```

## Release

Publish source from `adanos-software/adanos-php` and connect the repository to
Packagist as `adanos/adanos-php`.

## License

MIT
