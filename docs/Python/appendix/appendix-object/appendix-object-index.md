---
title: Object List
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
---
# Client Objects

| Object Name | Description                                                                                                                            |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| PushClient  | Subscription class. Used for websocket long connection push processing, such as real-time quote push, asset/order/position change push |
| QuoteClient | Market data class. Used for market data related interface processing, such as requesting K-lines, real-time prices                     |
| TradeClient | Trading class. Used for trading related interface processing, such as placing orders, modifying orders                                 |

# Account Classes

**Prime/Paper Trading Account**

| Object Name                                                       | Reference Path                                        | Description                                          |
| ----------------------------------------------------------------- | ----------------------------------------------------- | ---------------------------------------------------- |
| [PortfolioAccount](/docs/appendix-object-detail#portfolioaccount) | tigeropen.trade.domain.prime_account.PortfolioAccount | Account asset information                            |
| [Segment](/docs/appendix-object-detail#segment)                   | tigeropen.trade.domain.prime_account.Segment          | Assets divided by trading varieties (futures/stocks) |
| [CurrencyAsset](/docs/appendix-object-detail#currencyasset)       | tigeropen.trade.domain.prime_account.CurrencyAsset    | Cash asset information                               |

**Global Account**

| Object Name                                                             | Reference Path                                  | Description                    |
| ----------------------------------------------------------------------- | ----------------------------------------------- | ------------------------------ |
| [PortfolioAccount](/docs/appendix-object-detail#portfolioaccountglobal) | tigeropen.trade.domain.account.PortfolioAccount | Account asset information      |
| [Account](/docs/appendix-object-detail#accountglobal)                   | tigeropen.trade.domain.account.Account          | Summarized account information |
| [CommoditySegment](/docs/appendix-object-detail#commoditysegmentglobal) | tigeropen.trade.domain.account.CommoditySegment | Futures asset information      |
| [SecuritySegment](/docs/appendix-object-detail#securitysegmentglobal)   | tigeropen.trade.domain.account.SecuritySegment  | Stock asset information        |
| [MarketValue](/docs/appendix-object-detail#marketvalueglobal)           | tigeropen.trade.domain.account.MarketValue      | Market value object            |

# Trading Classes

| Object Name                                           | Reference Path                           | Description                              |
| ----------------------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| [Position](/docs/appendix-object-detail#position)     | tigeropen.trade.domain.position.Position | Position object                          |
| [Order](/docs/appendix-object-detail#order)           | tigeropen.trade.domain.order.Order       | Order object                             |
| [OrderLeg](/docs/appendix-object-detail#orderleg)     | tigeropen.trade.domain.order.OrderLeg    | Additional order object                  |
| [AlgoParams](/docs/appendix-object-detail#algoparams) | tigeropen.trade.domain.order.AlgoParams  | Algorithmic order (VWAP/TWAP) parameters |
| [Contract](/docs/appendix-object-detail#contract)     | tigeropen.trade.domain.contract.Contract | Contract object                          |

# Market Data Classes

| Object Name                                               | Reference Path                                    | Description          |
| --------------------------------------------------------- | ------------------------------------------------- | -------------------- |
| [MarketStatus](/docs/appendix-object-detail#marketstatus) | tigeropen.quote.domain.market_status.MarketStatus | Market status object |
| [OptionFilter](/docs/appendix-object-detail#optionfilter) | tigeropen.quote.domain.filter.OptionFilter        | Option filter        |
