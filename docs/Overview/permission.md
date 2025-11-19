---
title: Market Data Permissions
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
---
### Stocks & ETFs

| Market Data Level                     | Description                                                                                                                                 |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| US Stock Level 1 Basic Market Data    | Level 1 data allows you to view the latest stock prices, detailed trade-by-trade data, and the best bid and ask data.                       |
| US Stock Level 2 Advanced Market Data | Level 2 data provides deep market information, including 40 levels of depth data, volume-price distribution charts, and large order alerts. |

## Historical Market Data Limitations & Subscription Limits

Clients who meet certain trading volume or total asset requirements can obtain corresponding historical market data permissions.
Note: After meeting the tier requirements, you will have access to historical data (such as K-line data) and subscription quota for symbols. Real-time market data permissions (such as real-time quotes, tick data, etc.) need to be purchased separately.

<table>
  <tr>
    <th rowspan="2" colspan="2">Meet any one of the requirements</th>
    <th colspan="3">Historical Data Pull Quota</th>
    <th colspan="2">Subscription Quota</th>
  </tr>

  <tr>
    <th>Stock/ETF Quantity Limit</th>
    <th>Options Quantity Limit</th>
    <th>Futures Quantity Limit</th>
    <th>Standard Market Data</th>
    <th>Level 2 Market Data</th>
  </tr>

  <tr>
    <td colspan="2" style={{ textAlign: "center" }}>API Access Enabled</td>
    <td>20</td>
    <td>10</td>
    <td>20</td>
    <td>20</td>
    <td>10</td>
  </tr>

  <tr>
    <td>Total Assets > $10,000 USD</td>
    <td>Trading Volume > $100,000 USD</td>
    <td>200</td>
    <td>20</td>
    <td>200</td>
    <td>100</td>
    <td>20</td>
  </tr>

  <tr>
    <td>Total Assets > $50,000 USD</td>
    <td>Trading Volume > $500,000 USD</td>
    <td>500</td>
    <td>50</td>
    <td>500</td>
    <td>500</td>
    <td>100</td>
  </tr>

  <tr>
    <td>Total Assets > $500,000 USD</td>
    <td>Trading Volume > $2,000,000 USD</td>
    <td>1000</td>
    <td>100</td>
    <td>1000</td>
    <td>1000</td>
    <td>200</td>
  </tr>

  <tr>
    <td>Total Assets > $1,000,000 USD</td>
    <td>Trading Volume > $5,000,000 USD</td>
    <td>2000</td>
    <td>200</td>
    <td>2000</td>
    <td>2000</td>
    <td>500</td>
  </tr>
</table>

### User Tier Explanation

* Total assets are calculated as the average of daily closing assets for the most recent complete natural week (Monday to Sunday), denominated in USD. Individual clients are calculated based on the combined total assets of their Prime Account and Global Account; institutional clients are calculated based on the total assets of all main and sub-accounts.
* Trading volume calculation: The larger value between the previous natural month's cumulative trading volume and the current natural month's cumulative trading volume is used as the reference.
* Client tier update rules: The system automatically updates client tiers weekly, typically every Tuesday at 8:00 AM (GMT+8).

### Historical Data Pull Quota Explanation

* Historical data includes K-line and intraday data
* Each Symbol's historical data request consumes 1 subscription quota when first requested. Repeat requests for the same Symbol within 30 days do not consume additional quota.
* For the same Symbol, regardless of what period or type of K-line data is requested, it counts as 1 quota and is not cumulative.
* If the Symbol supports historical intraday data, historical intraday and historical K-line data share the same quota, consuming only 1 quota in total.
  * Example: Suppose you have 20 stock historical data pull quotas. When you request AAPL's historical daily K, weekly K, and historical intraday data on April 18, 2020, the system will deduct 1 quota. Subsequently, from April 18, 2020 to May 18, 2020, any additional requests for AAPL's K-line or intraday data will not consume additional quota. If you pull historical data for 12 different stocks within this period, you will have 8 remaining quotas by May 18, 2020.

### Subscription Quota Explanation

* Standard market data and Level 2 market data (depth quotes) are counted separately as independent categories. Except for Level 2 market data, basic market quotes, tick-by-tick transaction data, intraday data, etc., are all classified as standard market data, with standard market data quotas applying separately to each type of data in this category.
  * Example: If you have 20 standard market data quotas and 10 Level 2 market data quotas. When subscribing to HK.00700's basic market quotes and real-time tick-by-tick transaction data, 1 quota is deducted from each standard market data type, leaving 19 quotas for basic quotes and 19 quotas for tick-by-tick data. If you subsequently add a Level 2 market data subscription for HK.00700, it consumes 1 Level 2 quota, leaving 9 remaining.
* Changes in tier level do not invalidate existing market data subscriptions.

<br />

## Historical Data Specifications

### Stocks

| Metric                                    | Storage Period                                                 | Specific Fields                         | Notes                                                   |
| ----------------------------------------- | -------------------------------------------------------------- | --------------------------------------- | ------------------------------------------------------- |
| Daily K                                   | Complete                                                       | Timestamp, OHLC, volume, turnover       | Daily K has both non-adjusted and forward-adjusted data |
| Weekly K and Monthly K                    | Complete                                                       | Timestamp, OHLC, volume, turnover       | Non-adjusted data only                                  |
| 1min K, 5min K, 15min K, 30min K, 60min K | Last 10 years                                                  | Timestamp, OHLC, volume, turnover       |                                                         |
| Historical Intraday                       | Jan 2015 ~ Present                                             | Timestamp, volume, price, average price |                                                         |
| Tick-by-tick                              | Real-time: Last 5000 records<br />Historical: Last trading day |                                         | Expired data is deleted 30 minutes before market open   |

> Corresponding APIs:
> [get_bars](/docs/quote-stock#get_bars) (Python)
> [QuoteKlineRequest](/docs/quote-stock-java#kine_request) (Java)

<br />

### Options

| Metric       | Storage Period   | Specific Fields                                        |
| ------------ | ---------------- | ------------------------------------------------------ |
| Daily K      | Complete         | Timestamp, OHLC, volume, previous close, open interest |
| 1 minute     | Complete         | Timestamp, OHLC, volume                                |
| Tick-by-tick | Last trading day |                                                        |

> Corresponding APIs:
> [get_option_bars](/docs/quote-option#get_option_bars) (Python)
> [OptionKlineQueryV2Request](/docs/quote-option-java#option_kline_request) (Java)

<br />

### Futures

| Metric                        | Storage Period      | Specific Fields                                                          | Notes                                                                           |
| ----------------------------- | ------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| Daily K, Weekly K, Monthly K  | Complete            | Timestamp, last update time, OHLC, volume, previous close, open interest |                                                                                 |
| 1min, 2min, 5min, etc. K-line | Aug 2017 ~ Present  | Timestamp, last update time, OHLC, volume                                |                                                                                 |
| Tick-by-tick                  | Current trading day |                                                                          | Previous day's tick data is deleted one minute before current day's market open |

> Corresponding APIs:
> [get_future_bars](/docs/quote-future#get_future_bars) (Python)
> [FutureKlineRequest](/docs/quote-future-java#future_kline_request) (Java)

<br />

### Shanghai-Hong Kong Stock Connect and Shenzhen-Hong Kong Stock Connect Stocks

| Metric                 | Storage Period     | Specific Fields                                                  | Notes                                                                  |
| ---------------------- | ------------------ | ---------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Daily K                | Complete           | Date, OHLC, volume                                               | Daily K has non-adjusted, forward-adjusted, and backward-adjusted data |
| Weekly K and Monthly K | Complete           |                                                                  | Non-adjusted, forward-adjusted, and backward-adjusted data             |
| 1min, 5min Intraday    | Last 2 weeks       | Timestamp, price, average price, volume, cumulative daily volume |                                                                        |
| 1min K                 | Last 3 months      | Timestamp, OHLC, volume                                          |                                                                        |
| Historical Intraday    | Dec 2019 ~ Present | Timestamp, OHLC, volume, average price                           |                                                                        |
| Tick-by-tick           | Last 2000 records  |                                                                  | Expired data is deleted and cannot be queried                          |
