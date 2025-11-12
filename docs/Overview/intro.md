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

TradeUP OpenAPI Platform provides API services for individual developers and institutional clients. To facilitate user access, we have developed the OpenAPI SDK. The OpenAPI SDK encapsulates TradeUP's underlying interfaces, allowing trading programs written in a user-selected programming language (currently supporting Java/Python/C++/C#) to conveniently call OpenAPI interfaces to use TradeUP's market data, trading, and push services. Currently, the TradeUP API supports operations on all account types, including Live and Paper Trading accounts.

<Callout icon="📘" theme="info">
  This document contains the upgraded Python / Java API documentation. The interface content remains consistent with the old version. The new version focuses on improving the reading experience, adds an **AI Assistant**, and will be continuously updated and iterated for a long time.

  **Python** ([New Version](https://docs-en.itigerup.com/docs/prepare#/)/[Old Version](https://quant.itigerup.com/openapi/en/python/overview/introduction.html)) **｜** **Java** ([New Version](https://docs-en.itigerup.com/docs/prepare-java#/)/[Old Version](https://quant.itigerup.com/openapi/en/java/overview/introduction.html))**｜** **C++** [Documentation](https://quant.itigerup.com/openapi/en/cpp/overview/introduction.html)**｜** **C#** [Documentation](https://quant.itigerup.com/openapi/en/csharp/overview/introduction.html)
</Callout>

## Target Users

Mainly suitable for **retail** or **institutional** investors with certain development capabilities and research into quantitative strategies.

## Core Functions

* **Account Information**: Query account assets and holdings
* **Trade Management**: Create, modify, cancel orders; query order status and trade details
* **Market Data Query**: Obtain market data for U.S. Equities and Options
* **Real-time Push**: Order changes, asset and holding updates, market data changes

## Supported Product List

<table>
  <thead>
    <tr>
      <th>Market</th>
      <th>Product</th>
      <th>Live</th>
      <th>Paper Trading</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td rowspan="3">US</td>
      <td>Stocks, ETFs (fractional shares, Live only)</td>
      <td>✓</td>
      <td>✓</td>
    </tr>

    <tr>
      <td>Options</td>
      <td>✓</td>
      <td>✓</td>
    </tr>
  </tbody>
</table>

<Callout icon="⚠️" theme="warn">
  **CAUTION**

  1. Live accounts support extended hours and overnight orders for US stocks; Paper Trading accounts may have order time restrictions.
  2. Margin trading is only supported for select stocks.
</Callout>

## Trade Order Types

Supports various order types to meet different trading strategies and risk control needs:

* Basic orders: Market, Limit, Stop, Stop Limit
* Algorithmic orders: TWAP, VWAP, Fan, Covert, Oasis, POV

## Market Data Access

| Market | Product      | Market Data                         |
| ------ | ------------ | ----------------------------------- |
| US     | Stocks, ETFs | Level 1, Level 2 (Nasdaq TotalView) |
| US     | Options      | Level 1                             |

## Free to Use

After completing account opening and funding, you can activate and use OpenAPI. The fees are as follows:

**Transaction Fees**: Trades placed through OpenAPI will incur the same commissions and fees as on the TradeUP app. Please refer to our <Anchor label="Pricing page" target="_blank" href="https://www.tradeup.com/pricing">Pricing page</Anchor> for details. 

<Callout icon="⚠️" theme="warn">
  **CAUTION**

  **Market Data Fees** API market data access is independent of the app and needs to be purchased separately. For details, please contact service@tradeup.com 
</Callout>

## How to Activate

* **Retail Investors**: Once your account has been opened and funded, you can log in to your TradeUP account on the <Anchor label="Developer Platform" target="_blank" href="https://www.tradeup.com/login?next=https%3A%2F%2Fdeveloper.tradeup.com%2Fprofile&lang=en_US">Developer Platform</Anchor> to complete the onboarding process. Please note your OpenAPI Account ID circled below, which differs from your TradeUP Account ID.

<Image border={false} src="https://files.readme.io/dcc028bf5dbbb77aa53ab98f192fcfa19d8b5254619b58ece2f199aafb5063c4-image.png" />

<br />

* **Institutional Investors**: Once your account has been opened and funded, you can log in to your TradeUP account on the <Anchor label="Institutional Hub" target="_blank" href="https://www.tradeup.com/acct/settings/trade/openapi">Institutional Hub</Anchor>. Head to Trade Setting>OpenAPI Authority to complete the onboarding process.

<Image border={false} src="https://files.readme.io/cd85e8ca68b8b22bf44ac527725fb2b2c2bce64dba8f47ca97ca89e490a4c8de-image.png" />

Please find your OpenAPI Account ID on the User Data tab by clicking the edit button. Note that this is different from your TradeUP Account ID.

<Image border={false} src="https://files.readme.io/5c86c04ee9ff6035a55b099f9fc17be309e7a81882d8111775140f25f810cd54-image.png" />

Institutional users will be required to enter a secret_key on the properties configuration file, which you can find circled below.

<Image border={false} src="https://files.readme.io/029202fcdb679d6291566337453cf9679d806fdb0e18092edea8c628d64f15ea-image.png" />

If you encounter any issues during the setup process, feel free to contact us at [service@tradeup.com](mailto:service@tradeup.com)

<br />
