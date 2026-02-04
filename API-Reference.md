# API Reference

This page provides a complete reference for all the methods available in the Marketstack PHP SDK.

## Common Methods (All Endpoints)

These methods are available on all endpoints.

| Method                      | Description                                           |
| --------------------------- | ----------------------------------------------------- |
| `symbols(string ...$symbols)` | A list of stock symbols to retrieve data for.         |
| `limit(int $limit)`           | The number of results to return.                      |
| `offset(int $offset)`         | The pagination offset.                                |
| `sort(string $order)`         | The sort order (`ASC` or `DESC`).                     |
| `collect()`                 | Execute and return a Collection of DTOs.              |
| `dto()`                     | Execute and return a single DTO or `null`.            |
| `json()`                    | Execute and return a raw JSON array.                  |
| `get()`                     | Execute and return a raw HTTP Response.               |
| `buildUrl()`                | Build the full URL for debugging.                     |

## EOD Specific Methods

| Method                      | Description                                           |
| --------------------------- | ----------------------------------------------------- |
| `dateFrom(string $date)`      | The start date for the data range (YYYY-MM-DD).       |
| `dateTo(string $date)`        | The end date for the data range (YYYY-MM-DD).         |
| `date(string $date)`          | The specific date to retrieve data for (YYYY-MM-DD).  |
| `latest(string $symbol)`      | Get the latest EOD data for a single symbol.          |
| `exchange(string $exchange)`  | Filter by the MIC code of the stock exchange.         |

## Intraday Specific Methods

| Method                        | Description                                                                   |
| ----------------------------- | ----------------------------------------------------------------------------- |
| `interval(string $interval)`  | The time interval (`1min`, `5min`, `10min`, `15min`, `30min`, `1hour`).         |
| `dateFrom(string $date)`      | The start date for the data range (YYYY-MM-DD).                               |
| `dateTo(string $date)`        | The end date for the data range (YYYY-MM-DD).                                 |
| `latest()`                    | Get the latest intraday data for the specified symbols.                       |
| `exchange(string $exchange)`  | Filter by the MIC code of the stock exchange.                                 |

## Tickers Specific Methods

| Method                      | Description                                           |
| --------------------------- | ----------------------------------------------------- |
| `search(string $search)`      | Search for tickers by a keyword.                      |
| `exchange(string $exchange)`  | Filter tickers by the stock exchange's MIC code.      |
| `ticker(string $symbol)`      | Get information for a specific ticker symbol.         |

## Exchanges Specific Methods

| Method                 | Description                                              |
| ---------------------- | -------------------------------------------------------- |
| `search(string $search)` | Search for exchanges by a keyword.                       |
| `mic(string $mic)`     | Get information for a specific exchange by its MIC code. |
| `tickers()`            | Get all tickers for the specified exchange.              |

## Currencies Specific Methods

| Method              | Description                                          |
| ------------------- | ---------------------------------------------------- |
| `code(string $code)` | Get information for a specific currency by its code. |

## Timezones Specific Methods

| Method                        | Description                                |
| ----------------------------- | ------------------------------------------ |
| `timezone(string $timezone)` | Get information for a specific timezone.   |
