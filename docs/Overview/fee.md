---
title: Trading and Data Fees
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
---
## Trading Fees

There are **no additional charges** for trading via OpenAPI; trading fees are consistent with those incurred through the APP. For specific fee standards, please refer to the [official fee description](/docs/contact#commission_link).

<br />

## Market Data Fees

OpenAPI's market data permissions are **independent of PC/APP** and must be purchased separately.

They will not conflict with PC/APP market data permissions.

The market data provided by OpenAPI offers **lower latency and faster updates**.

<Callout icon="⚠️" theme="warn">
  **CAUTION**

  If you are simultaneously calling the API to obtain market data on multiple devices, please refer to the [ grab_quote_permission ](/docs/quote-common#grab_quote_permission) interface description for handling.
</Callout>

<br />

## Purchasing Market Data

**Retail clients** have two ways to purchase market data permissions:

1. Purchase on the [developer information page](https://developer.itigerup.com/profile);
2. Purchase in the APP, path: Tiger Trade APP - My - Market Data Permissions Store - API.

**Institutional clients** can purchase at the [Institutional Center](/docs/contact#institution_link), path: User Management - Market Data - API Market Data.

<br />

## Permission Inquiry

Query purchased market data permissions via API [Query Market Data Permissions get_quote_permission](/docs/quote-common#get_quote_permission)