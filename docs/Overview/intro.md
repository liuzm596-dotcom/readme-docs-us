---
title: Introduction
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
---
# Introduction

Tiger Brokers Open Platform provides API services for individual developers and institutional clients. To facilitate user access, we have developed the Open API SDK. The Open API SDK encapsulates Tiger Brokers' underlying interfaces, allowing trading programs written in a user-selected programming language (currently supporting Java/Python/C++/C#) to conveniently call Open API interfaces to use Tiger Brokers' market data, trading, and push services. Currently, the Tiger Brokers API supports operations on all account types under the user ID, including prime accounts, global accounts, and paper trading accounts.

<Callout icon="📘" theme="info">
  This document is for the upgraded Python / Java API documentation. The interface content remains consistent with the old version. The new version focuses on improving the reading experience, adds **AI Assistant**, and will be continuously updated and iterated for a long time. It is recommended to **prioritize its use**.

  **Python** ([New Version](https://docs-en.itigerup.com/docs/prepare#/)/[Old Version](https://quant.itigerup.com/openapi/en/python/overview/introduction.html)) **｜** **Java** ([New Version](https://docs-en.itigerup.com/docs/prepare-java#/)/[Old Version](https://quant.itigerup.com/openapi/en/java/overview/introduction.html))**｜** **C++** [Documentation](https://quant.itigerup.com/openapi/en/cpp/overview/introduction.html)**｜** **C#** [Documentation](https://quant.itigerup.com/openapi/en/csharp/overview/introduction.html)
</Callout>

## Target Users

Mainly suitable for **retail** or **institutional** investors with certain development capabilities and research into quantitative strategies.

## Core Functions

* **Account Information**: Query account assets and holdings
* **Trade Management**: Create, modify, cancel orders; query order status and trade details
* **Market Data Query**: Obtain market data for Equities, Options, Futures, Warrants, CBBCs, etc., supporting stock screeners and warrant/CBBC filtering
* **Real-time Push**: Order changes, asset and holding updates, market data changes

## Supported Product List

<table>
  <thead>
    <tr>
      <th>Market</th>
      <th>Product</th>
      <th>Prime</th>
      <th>Paper Trading</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td rowspan="3">US</td>
      <td>Stocks, ETFs (fractional shares, prime only)</td>
      <td>✓</td>
      <td>✓</td>
    </tr>

    <tr>
      <td>Options</td>
      <td>✓</td>
      <td>✓</td>
    </tr>

    <tr>
      <td>Futures</td>
      <td>✓</td>
      <td>✓</td>
    </tr>

    <tr>
      <td rowspan="5">Hong Kong</td>
      <td>Stocks, ETFs</td>
      <td>✓</td>
      <td>✓</td>
    </tr>

    <tr>
      <td>Options</td>
      <td>✓</td>
      <td>✓</td>
    </tr>

    <tr>
      <td>Futures</td>
      <td>✓</td>
      <td>✓</td>
    </tr>

    <tr>
      <td>Warrants</td>
      <td>✓</td>
      <td>✓</td>
    </tr>

    <tr>
      <td>CBBCs</td>
      <td>✓</td>

      <td />
    </tr>

    <tr>
      <td rowspan="2">Singapore</td>
      <td>Stocks, ETFs</td>
      <td>✓</td>
      <td>✓</td>
    </tr>

    <tr>
      <td>Futures</td>
      <td>✓</td>
      <td>✓</td>
    </tr>

    <tr>
      <td rowspan="2">Australia</td>
      <td>Stocks, ETFs</td>
      <td>✓</td>
      <td>✓</td>
    </tr>
  </tbody>
</table>

<Callout icon="⚠️" theme="warn">
  **CAUTION**

  1. Prime accounts support pre-market and after-market orders for US stocks; paper trading accounts may have order time restrictions.
  2. Margin trading is only supported for selected stocks.
</Callout>

## Trade Order Types

Supports various order types to meet different trading strategies and risk control needs:

* Market order, Limit order, Stop order, Stop Limit order, Trailing Stop order, Bracket order
* Algorithmic orders: TWAP, VWAP

## Market Data Permissions

| Market    | Underlying Category | Permission                               |
| --------- | ------------------- | ---------------------------------------- |
| US        | Stocks, ETFs        | Level 1, Level 2 Deep Market Data        |
| US        | Futures             | CBOE and other exchange permissions      |
| US        | Options             | Level 1                                  |
| Hong Kong | Stocks, ETFs        | Level 1 (Free), Level 2 Deep Market Data |
| Hong Kong | Futures, Options    | Level 1, Level 2 Deep Market Data        |

## Free to Use

After completing account opening and funding, you can activate and use Open API. The fee rules are as follows:

**Transaction Fees**: Trading through Open API is consistent with the APP, with **no additional fees**. For details on trading commissions and other charges, please refer to the Tiger Brokers official website. [fee description](https://docs.itigerup.com/docs/contact#commission_link).

<Callout icon="⚠️" theme="warn">
  **CAUTION**

  **Market Data Fees** API market data permissions are independent of the APP and need to be purchased separately. For details, please see [Fees and Permissions](https://docs-en.itigerup.com/docs/fee#/)
</Callout>

## How to Activate

* **Retail Investors**: Complete online account opening and funding → Visit [OpenAPI Activation Page](https://developer.itigerup.com/profile) → Authenticate and use.
* **Institutional Investors**: Register developer information through the institutional backend → Complete activation → For details, see [Institutional Account Center](https://docs-en.itigerup.com/update/docs/contact#institution_link).

If you encounter any problems during the activation process, please [**contact us**](/docs/contact#/).

<br />
