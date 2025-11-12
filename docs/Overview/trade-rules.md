---
title: Order and Trading Rules
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
---
## Trading Hours

**US Stocks**

| Pre-market (Mon-Fri) | Market Hours (Mon-Fri) | After-market (Mon-Fri) | Overnight Trading (Sun-Fri) |
| -------------------- | ---------------------- | ---------------------- | --------------------------- |
| 04:00 – 09:30 ET     | 09:30 – 16:00 ET       | 16:00 – 20:00 ET       | 20:00 – 04:00 ET            |

<br />

## Trading Order Types

| Order Type       | Description                                                                                                                                                                                                                                                                                                                                                                                           |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Market Order     | A market order guarantees a fill or execution, but unlike a limit order, a market order provides no price protection. The price at which you actually execute (or fill) the trade can deviate from the last traded price, ending up with a price higher or lower than the market value you have previously seen due to the high volatility of the market or low trading volume of certain securities. |
| Limit Order      | A limit order allows investors to buy and sell securities at a specific limit price or better. Investors often use limit orders to have more control over execution prices. With a limit order, the range of price is specified by the investor, but the order may not be executed at exactly the price specified. It can be executed at a more favorable price than the specified one.               |
| Stop Order       | A stop order is an order to buy or sell a stock once the price of the stock reaches a specific price, known as the stop price. When the stock hits your stop price, the stop order becomes a market order. The market order is executed at the best price currently available.                                                                                                                        |
| Stop Limit Order | A stop limit order has both features of a stop order and a limit order. When the stock hits a stop price that you set, it triggers a limit order. Then, the limit order is executed at your limit price or better.                                                                                                                                                                                    |

<br />

### Order Types Supported by Each Market

#### United States

**Stocks, ETFs**

| Order Type          | Duration            | During Market | Pre/After Market | Overnight Trading | 24 Hour Trading | Pre-placed Orders |
| ------------------- | ------------------- | ------------- | ---------------- | ----------------- | --------------- | ----------------- |
| Limit Order         | DAY/GTC             | ✓             | ✓                | ✓                 | ✓               | ✓                 |
| Market Order        | DAY/GTC             | ✓             | ×                | ×                 | ×               | ×                 |
| Stop Limit Order    | DAY/GTC             | ✓             | ✓                | ×                 | ×               | ✓                 |
| Stop Order          | DAY/GTC             | ✓             | ×                | ×                 | ×               | ✓                 |
| Conditional Order   | DAY/GTC             | ✓             | ×                | ×                 | ×               | ×                 |
| Attached Order      | DAY/GTC             | ✓             | ×                | ✓                 | ✓               | ×                 |
| Bracket Order       | DAY/GTC             | ✓             | ✓                | ×                 | ×               | ✓                 |
| Trailing Stop Order | DAY/GTC             | ✓             | ×                | ×                 | ×               | ×                 |
| TWAP/VWAP Orders    | Based on order type | ✓             | ×                | ×                 | ×               | ×                 |

**Options**

| Order Type       | Duration            | During Market | Pre-placed Orders |
| ---------------- | ------------------- | ------------- | ----------------- |
| Limit Order      | DAY/GTC             | ✓             | ✓                 |
| Market Order     | DAY                 | ✓             | ×                 |
| Stop Limit Order | DAY/GTC             | ✓             | ✓                 |
| Bracket Order    | DAY/GTC             | ✓             | ✓                 |
| Attached Order   | Based on order type | ✓             | ×                 |
| Bracket Order    | Based on order type | ✓             | ×                 |

**Futures**

| Order Type        | Duration | During Market | Pre-placed Orders |
| ----------------- | -------- | ------------- | ----------------- |
| Limit Order       | DAY/GTC  | ✓             | ✓                 |
| Market Order      | DAY/GTC  | ✓             | ×                 |
| Stop Limit Order  | DAY/GTC  | ✓             | ✓                 |
| Stop Order        | DAY/GTC  | ✓             | ✓                 |
| Conditional Order | DAY/GTC  | ✓             | ×                 |
| Attached Order    | DAY/GTC  | ✓             | ×                 |
| Bracket Order     | DAY/GTC  | ✓             | ×                 |

#### Hong Kong

_There is a safety period after market close, pre-placed orders are not allowed during safety period_

**Stocks, ETFs**

| Order Type               | Duration            | During Market | Pre-placed Orders |
| ------------------------ | ------------------- | ------------- | ----------------- |
| Limit Order              | DAY/GTC             | ✓             | ✓                 |
| Market Order             | DAY/GTC             | ✓             | ×                 |
| Stop Limit Order         | DAY/GTC             | ✓             | ✓                 |
| Stop Order               | DAY/GTC             | ✓             | ✓                 |
| Conditional Order        | DAY/GTC             | ✓             | ×                 |
| Attached Order           | DAY/GTC             | ✓             | ✓                 |
| Bracket Order            | DAY/GTC             | ✓             | ✓                 |
| Pre-market Auction Order | DAY/GTC             | ✓             | ×                 |
| Trailing Stop Order      | Based on order type | ✓             | ×                 |
| TWAP/VWAP Orders         | Based on order type | ✓             | ×                 |

**Options**

| Order Type       | Duration | During Market | Pre-placed Orders |
| ---------------- | -------- | ------------- | ----------------- |
| Limit Order      | DAY/GTC  | ✓             | ✓                 |
| Market Order     | DAY      | ✓             | ×                 |
| Stop Limit Order | DAY/GTC  | ✓             | ✓                 |
| Stop Order       | DAY/GTC  | ✓             | ✓                 |

**Warrants, CBBCs**

| Order Type        | Duration            | During Market | Pre-placed Orders |
| ----------------- | ------------------- | ------------- | ----------------- |
| Limit Order       | DAY/GTC             | ✓             | ✓                 |
| Stop Limit Order  | DAY/GTC             | ✓             | ×                 |
| Conditional Order | DAY/GTC             | ✓             | ×                 |
| Attached Order    | Based on order type | ✓             | ×                 |
| Bracket Order     | Based on order type | ✓             | ×                 |

#### Singapore

_There is a safety period after market close, pre-placed orders are not allowed during safety period_

**Stocks, ETFs**

| Order Type          | Duration | During Market |
| ------------------- | -------- | ------------- |
| Limit Order         | DAY/GTC  | ✓             |
| Market Order        | DAY/GTC  | ✓             |
| Stop Limit Order    | DAY/GTC  | ✓             |
| Stop Order          | DAY/GTC  | ✓             |
| Conditional Order   | DAY/GTC  | ✓             |
| Attached Order      | DAY/GTC  | ✓             |
| Bracket Order       | DAY/GTC  | ✓             |
| Trailing Stop Order | DAY/GTC  | ✓             |

#### Australia

_There is a safety period after market close, pre-placed orders are not allowed during safety period_

**Stocks, ETFs**

| Order Type          | Duration | During Market |
| ------------------- | -------- | ------------- |
| Limit Order         | DAY/GTC  | ✓             |
| Market Order        | DAY/GTC  | ✓             |
| Stop Limit Order    | DAY/GTC  | ✓             |
| Stop Order          | DAY/GTC  | ✓             |
| Conditional Order   | DAY/GTC  | ✓             |
| Attached Order      | DAY/GTC  | ✓             |
| Bracket Order       | DAY/GTC  | ✓             |
| Trailing Stop Order | DAY/GTC  | ✓             |
