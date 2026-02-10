---
title: Get Contract - EC
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
---
## Contract Introduction

A contract refers to the trading object or underlying asset (such as a stock or an option), which is uniformly formulated by the exchange. For example, when purchasing Tiger Brokers' stock, it can be uniquely identified through the symbol "TIGR" and market information (`market=US`, US market). Through contract information, we can uniquely determine an underlying asset when placing orders or obtaining market data. Common contracts include stock contracts, option contracts, futures contracts, etc.

Most contracts (such as stocks, CFDs, indices, or forex) can be uniquely determined by the following **four basic** attributes:

* Symbol: Generally, US stocks, UK stocks and other contract codes are English letters, while Hong Kong stocks, A-shares and other contract codes are numbers. For example, Tiger Brokers' symbol is TIGR.
* Security Type: Common contract types include: STK (stock), OPT (option), FUT (futures), CASH (forex). For example, Tiger Brokers' stock contract type is STK.
* Currency: Common currencies include USD (US Dollar), HKD (Hong Kong Dollar).
* Exchange: STK-type contracts generally don't use the exchange field as orders are automatically routed. Futures contracts all use the exchange field.

Some contracts (such as options and futures) require additional information to be uniquely identified due to their more complex nature.

The following are several common types of contracts and their constituent elements.

**Stock**

```java
ContractItem contract = new ContractItem();
contract.setSymbol("TIGR");
contract.setSecType("STK");
contract.setCurrency("USD"); //Optional, defaults to USD when placing orders
contract.setMarket("US"); //Optional, contract market including US (US market), HK (Hong Kong market), CN (China market), SG (Singapore market), AU (Australia market), etc. Defaults to US when placing orders
```

**Option**

Tiger API's option contracts support **two** methods:

* One is the four-element method: symbol (stock code), expiry (option expiration date), strike (option strike price), right (option direction).

* The other is the standard OCC option contract format with a fixed length of 21 characters, containing four parts:

  * The code of the related stock or ETF, such as (AAPL), fixed at six characters, with insufficient digits filled with spaces
  * Option expiration date, 6 digits, format: yymmdd
  * Option type, value is P or C, representing put or call
  * Option strike price, value is price x 1000, fixed at 8 digits, with insufficient leading digits filled with 0

    <Image border={false} src="https://files.readme.io/ebadb11286d530457a6c827b58dec5213b36c103e5a2b3ccc7aa876aa63653ed-image.png" />

```java
ContractItem contract = new ContractItem();
contract.setSymbol("AAPL");
contract.setSecType("OPT");
contract.setCurrency("USD");
contract.setExpiry("20180821");
contract.setStrike(30D);
contract.setRight("CALL");
contract.setMultiplier(100.0D);
contract.setMarket("US"); //Optional
```

**Futures**

```java
ContractItem contract = new ContractItem();
contract.setSymbol("CL1901");
contract.setSecType("FUT");
contract.setExchange("SGX");
contract.setCurrency("USD");
contract.setExpiry("20190328");
contract.setMultiplier(1.0D);
```

**Fund**

```java
ContractItem contract = new ContractItem();
contract.setSymbol("IE00B11XZ988.USD");
contract.setSecType("FUND");
```

***

## Get Single Contract Information

**Corresponding Request Class: ContractRequest**

**Description**

Get contract information required for trading.
Note that global accounts and prime accounts return different numbers of `ContractItem` field values. It's recommended to use the same account for getting contracts and placing orders.

**Input Parameters**

`com.tigerbrokers.stock.openapi.client.https.request.contract.ContractRequest`

| Parameter  | Type   | Required | Description                                                                                               |
| ---------- | ------ | -------- | --------------------------------------------------------------------------------------------------------- |
| account    | string | Yes      | User authorized account, e.g.: 572386                                                                     |
| symbol     | string | Yes      | Stock code, e.g.: 00700/AAPL                                                                              |
| sec_type   | string | Yes      | STK/OPT/FUT                                                                                               |
| currency   | string | No       | USD/HKD/CNH                                                                                               |
| expiry     | string | No       | Expiration date, required for options, format: yyyyMMdd                                                   |
| strike     | double | No       | Strike price, required for options                                                                        |
| right      | string | No       | CALL/PUT, required for options                                                                            |
| exchange   | string | No       | Exchange (US stocks: SMART, HK stocks: SEHK, Shanghai-HK Connect: SEHKNTL, Shenzhen-HK Connect: SEHKSZSE) |
| secret_key | string | No       | Trader secret key, for institutional users only                                                           |

**Response**

`com.tigerbrokers.stock.openapi.client.https.response.contract.ContractResponse`

The data item fields are as follows:
`com.tigerbrokers.stock.openapi.client.https.domain.contract.item.ContractItem`

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Name
      </th>

      <th>
        Example
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        identifier
      </td>

      <td>
        CL2109/AAPL
      </td>

      <td>
        Unique identifier, stock identifier is the same as symbol, option is a 21-character identifier like 'AAPL  220729C00150000', futures identifier
      </td>
    </tr>

    <tr>
      <td>
        symbol
      </td>

      <td>
        LRN
      </td>

      <td>
        Stock code, option contract symbol is the corresponding underlying asset code
      </td>
    </tr>

    <tr>
      <td>
        secType
      </td>

      <td>
        STK
      </td>

      <td>
        STK (stock)/OPT (option)/FUT (futures)/WAR (warrant)/IOPT (CBBC), etc., default STK
      </td>
    </tr>

    <tr>
      <td>
        name
      </td>

      <td>
        K12 INC
      </td>

      <td>
        Stock name
      </td>
    </tr>

    <tr>
      <td>
        localSymbol
      </td>

      <td>
        1033
      </td>

      <td>
        **Global account specific**, used for identifying warrants and CBBCs in Hong Kong stocks
      </td>
    </tr>

    <tr>
      <td>
        currency
      </td>

      <td>
        USD
      </td>

      <td>
        USD/HKD/CNH
      </td>
    </tr>

    <tr>
      <td>
        exchange
      </td>

      <td>
        NYSE
      </td>

      <td>
        Stock exchange
      </td>
    </tr>

    <tr>
      <td>
        primaryExchange
      </td>

      <td>
        NYSE
      </td>

      <td>
        Stock listing exchange
      </td>
    </tr>

    <tr>
      <td>
        market
      </td>

      <td>
        US
      </td>

      <td>
        Market, e.g.: US/HK/CN
      </td>
    </tr>

    <tr>
      <td>
        expiry
      </td>

      <td>
        20171117
      </td>

      <td>
        **Options and futures specific**, option or futures expiration date
      </td>
    </tr>

    <tr>
      <td>
        contractMonth
      </td>

      <td>
        201804
      </td>

      <td>
        **Futures specific**, contract delivery month
      </td>
    </tr>

    <tr>
      <td>
        right
      </td>

      <td>
        PUT
      </td>

      <td>
        **Options specific**, option direction, CALL or PUT
      </td>
    </tr>

    <tr>
      <td>
        strike
      </td>

      <td>
        24.0
      </td>

      <td>
        **Options specific**, option strike price
      </td>
    </tr>

    <tr>
      <td>
        multiplier
      </td>

      <td>
        0.0
      </td>

      <td>
        **Options and futures specific**, multiplier, quantity per lot
      </td>
    </tr>

    <tr>
      <td>
        lotSize
      </td>

      <td>
        100
      </td>

      <td>
        Stock quantity per lot
      </td>
    </tr>

    <tr>
      <td>
        minTick
      </td>

      <td>
        0.001
      </td>

      <td>
        Minimum tick size
      </td>
    </tr>

    <tr>
      <td>
        tickSizes
      </td>

      <td>
        `[{"begin":"0","end":"1",
                                                                                "tickSize":1.0E-4,"type":"CLOSED"},{"begin":"1","end":"Infinity",
                                                                                "tickSize":0.01,"type":"OPEN"}]`
      </td>

      <td>
        Minimum tick size price ranges, when order price is within the begin and end range, it must meet tickSize requirements. begin: left price range, end: right price range, type: range type OPEN/OPEN_CLOSED/CLOSED/CLOSED_OPEN (open interval/left open right closed/closed interval/left closed right open), tickSize: minimum price unit
      </td>
    </tr>

    <tr>
      <td>
        marginable
      </td>

      <td>
        true
      </td>

      <td>
        Whether margin trading is available
      </td>
    </tr>

    <tr>
      <td>
        shortable
      </td>

      <td>
        true
      </td>

      <td>
        Whether short selling is allowed
      </td>
    </tr>

    <tr>
      <td>
        longInitialMargin
      </td>

      <td>
        1
      </td>

      <td>
        Long initial margin
      </td>
    </tr>

    <tr>
      <td>
        longMaintenanceMargin
      </td>

      <td>
        1
      </td>

      <td>
        Long maintenance margin
      </td>
    </tr>

    <tr>
      <td>
        shortInitialMargin
      </td>

      <td>
        0.35
      </td>

      <td>
        Short initial margin ratio
      </td>
    </tr>

    <tr>
      <td>
        shortMaintenanceMargin
      </td>

      <td>
        0.3
      </td>

      <td>
        Short maintenance margin ratio (has value for prime accounts, no value for global account contracts)
      </td>
    </tr>

    <tr>
      <td>
        shortableCount
      </td>

      <td>
        10000000
      </td>

      <td>
        Available short selling quantity
      </td>
    </tr>

    <tr>
      <td>
        shortFeeRate
      </td>

      <td>
        0
      </td>

      <td>
        Short selling fee rate
      </td>
    </tr>

    <tr>
      <td>
        tradingClass
      </td>

      <td>
        LRN
      </td>

      <td>
        Contract trading class name
      </td>
    </tr>

    <tr>
      <td>
        tradeable
      </td>

      <td>
        true
      </td>

      <td>
        Whether tradeable (STK category only)
      </td>
    </tr>

    <tr>
      <td>
        continuous
      </td>

      <td>
        false
      </td>

      <td>
        **Futures specific**, whether it's a continuous contract
      </td>
    </tr>

    <tr>
      <td>
        lastTradingDate
      </td>

      <td>
        2019-01-01
      </td>

      <td>
        **Futures specific**, last trading date
      </td>
    </tr>

    <tr>
      <td>
        firstNoticeDate
      </td>

      <td>
        2019-01-01
      </td>

      <td>
        **Futures specific**, first notice date. Contracts cannot open long positions after the first notice date. Existing long positions will be forcibly closed before the first notice date (usually three trading days prior).
      </td>
    </tr>

    <tr>
      <td>
        lastBiddingCloseTime
      </td>

      <td>
        0
      </td>

      <td>
        **Futures specific**, bidding close time
      </td>
    </tr>

    <tr>
      <td>
        isEtf
      </td>

      <td>
        false
      </td>

      <td>
        Whether it's an ETF
      </td>
    </tr>

    <tr>
      <td>
        etfLeverage
      </td>

      <td>
        3
      </td>

      <td>
        ETF leverage multiple, only exists when the contract is an ETF
      </td>
    </tr>

    <tr>
      <td>
        discountedDayInitialMargin
      </td>

      <td>
        3069.0
      </td>

      <td>
        **Futures specific**, intraday discounted initial margin ratio
      </td>
    </tr>

    <tr>
      <td>
        discountedDayMaintenanceMargin
      </td>

      <td>
        2790.0
      </td>

      <td>
        **Futures specific**, intraday discounted maintenance margin ratio
      </td>
    </tr>

    <tr>
      <td>
        discountedTimeZoneCode
      </td>

      <td>
        CDT
      </td>

      <td>
        **Futures specific**, intraday discount time zone
      </td>
    </tr>

    <tr>
      <td>
        discountedStartAt
      </td>

      <td>
        17:30:00
      </td>

      <td>
        **Futures specific**, intraday discount start time
      </td>
    </tr>

    <tr>
      <td>
        discountedEndAt
      </td>

      <td>
        14:30:00
      </td>

      <td>
        **Futures specific**, intraday discount end time
      </td>
    </tr>

    <tr>
      <td>
        supportOvernightTrading
      </td>

      <td>
        true
      </td>

      <td>
        Whether overnight trading is supported (US stocks only)
      </td>
    </tr>

    <tr>
      <td>
        supportFractionalShare
      </td>

      <td>
        true
      </td>

      <td>
        Whether fractional share trading is supported (prime/paper trading accounts only)
      </td>
    </tr>
  </tbody>
</Table>

<br />

**Example**

```java
// Initialize client
TigerHttpClient client = TigerHttpClient.getInstance().clientConfig(ClientConfig.DEFAULT_CONFIG);

// Get stock contract
ContractRequest contractRequest = ContractRequest.newRequest(new ContractModel("AAPL"));
ContractResponse contractResponse = client.execute(contractRequest);
System.out.println("return stock contract:" + JSONObject.toJSONString(contractResponse));

// Get option contract
ContractModel model = new ContractModel("AAPL", SecType.OPT.name(),Currency.USD.name(), "20211126", 150D, Right.CALL.name());
contractRequest = ContractRequest.newRequest(model);
contractResponse = client.execute(contractRequest);
System.out.println("return option contract:" + JSONObject.toJSONString(contractResponse));

// Get warrant contract
ContractModel contractModel = new ContractModel("13745", SecType.WAR.name());
contractModel.setStrike(719.38D);
contractModel.setRight(Right.CALL.name());
contractModel.setExpiry("20211223");
ContractRequest contractRequest = ContractRequest.newRequest(contractModel);
ContractResponse contractResponse = client.execute(contractRequest);
System.out.println("return warrant contract:" + JSONObject.toJSONString(contractResponse));

// Get futures contract
ContractRequest contractRequest = ContractRequest.newRequest(
        new ContractModel("JPY2306", SecType.FUT.name()), "572386");
ContractResponse contractResponse = client.execute(contractRequest);
System.out.println("return future contract:" + JSONObject.toJSONString(contractResponse));
```

**Return Example**

```json
{
    "code":0,
    "data":{
        "closeOnly":false,
        "currency":"USD",
        "etf":false,
        "identifier":"AAPL",
        "localSymbol":"AAPL",
        "longInitialMargin":0.3,
        "longMaintenanceMargin":0.25,
        "marginable":true,
        "market":"US",
        "multiplier":1,
        "name":"Apple",
        "secType":"STK",
        "shortInitialMargin":0.35,
        "shortMaintenanceMargin":0.3,
        "symbol":"AAPL",
        "tickSizes":[
            {
                "begin":"0",
                "end":"1",
                "tickSize":0.0001,
                "type":"CLOSED"
            },
            {
                "begin":"1",
                "end":"Infinity",
                "tickSize":0.01,
                "type":"OPEN"
            }
        ],
        "tradeable":true,
        "tradingClass":"AAPL"
    },
    "message":"success",
    "sign":"cWxRpcxoN7fICIBBK9WAq18TVtG7ez7dGJaCWOjSLHR8sQINPImZmAly9ctwCseA004K1f/7MgiHz4P9u48YdG9Vm07mUYdiNGaNJ4o79hPMi6Vq5IGMGOYFw3MQ/bZr6ikndgDZS7qQwDpBfeqTTDvzfxWFOh080wHw0SzE+co=",
    "success":true,
    "timestamp":1680838347544
}
```

***

## Get Multiple Contract Information

**Corresponding Request Class: ContractsRequest**

**Description**

Get contract information required for trading, only supports STK and FUT.
Note that Global accounts and Prime accounts return different `ContractItem` fields. It's recommended to use the same account for getting contracts and placing orders.

<Callout icon="⚠️" theme="warn">
  **CAUTION**
  The batch contracts returned by prime accounts do not include **short quantity available** and **margin** fields
</Callout>

**Input Parameters**

`com.tigerbrokers.stock.openapi.client.https.request.contract.ContractsRequest`

| Parameter  | Type           | Required | Description                                              |
| ---------- | -------------- | -------- | -------------------------------------------------------- |
| account    | string         | Yes      | User authorized account e.g.: 572386                     |
| symbols    | `List<String>` | Yes      | Stock symbol list e.g.: 00700 / AAPL, max 50 per request |
| sec_type   | string         | Yes      | STK/FUT                                                  |
| currency   | string         | No       | USD/HKD/CNH                                              |
| secret_key | string         | No       | Trader secret key, for institutional users only          |

**Return**

`com.tigerbrokers.stock.openapi.client.https.response.contract.ContractsResponse`

Data item fields:
`com.tigerbrokers.stock.openapi.client.https.domain.contract.item.ContractItem`

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Name
      </th>

      <th>
        Example
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        identifier
      </td>

      <td>
        CL2109/AAPL
      </td>

      <td>
        Unique identifier, stock identifier same as symbol, options use 21-character identifier like 'AAPL  220729C00150000', futures identifier
      </td>
    </tr>

    <tr>
      <td>
        symbol
      </td>

      <td>
        LRN
      </td>

      <td>
        Stock symbol, for options contracts the symbol is the underlying asset symbol
      </td>
    </tr>

    <tr>
      <td>
        secType
      </td>

      <td>
        STK
      </td>

      <td>
        STK stock/OPT option/FUT futures/WAR warrant/IOPT bull bear certificate etc., default STK
      </td>
    </tr>

    <tr>
      <td>
        name
      </td>

      <td>
        K12 INC
      </td>

      <td>
        Stock name
      </td>
    </tr>

    <tr>
      <td>
        localSymbol
      </td>

      <td>
        1033
      </td>

      <td>
        **Global account only**, HK stocks used to identify warrants and bull bear certificates
      </td>
    </tr>

    <tr>
      <td>
        currency
      </td>

      <td>
        USD
      </td>

      <td>
        USD/HKD/CNH
      </td>
    </tr>

    <tr>
      <td>
        exchange
      </td>

      <td>
        NYSE
      </td>

      <td>
        Stock exchange
      </td>
    </tr>

    <tr>
      <td>
        primaryExchange
      </td>

      <td>
        NYSE
      </td>

      <td>
        Primary listing exchange
      </td>
    </tr>

    <tr>
      <td>
        market
      </td>

      <td>
        US
      </td>

      <td>
        Market /US/HK/CN
      </td>
    </tr>

    <tr>
      <td>
        expiry
      </td>

      <td>
        20171117
      </td>

      <td>
        **Options and futures only**, expiration date for options or futures
      </td>
    </tr>

    <tr>
      <td>
        contractMonth
      </td>

      <td>
        201804
      </td>

      <td>
        **Futures only**, contract delivery month
      </td>
    </tr>

    <tr>
      <td>
        right
      </td>

      <td>
        PUT
      </td>

      <td>
        **Options only**, option direction, CALL or PUT
      </td>
    </tr>

    <tr>
      <td>
        strike
      </td>

      <td>
        24.0
      </td>

      <td>
        **Options only**, option strike price
      </td>
    </tr>

    <tr>
      <td>
        multiplier
      </td>

      <td>
        0.0
      </td>

      <td>
        **Options and futures only**, multiplier, quantity per contract
      </td>
    </tr>

    <tr>
      <td>
        minTick
      </td>

      <td>
        0.001
      </td>

      <td>
        Minimum tick size
      </td>
    </tr>

    <tr>
      <td>
        tickSizes
      </td>

      <td>
        `[{"begin":"0","end":"1",
                                                                        "tickSize":1.0E-4,"type":"CLOSED"},{"begin":"1","end":"Infinity",
                                                                        "tickSize":0.01,"type":"OPEN"}]`
      </td>

      <td>
        **Stocks only**, minimum tick size price ranges, when order price is within begin and end range, must satisfy tickSize requirement. begin: left price range, end: right price range, type: range type OPEN/OPEN_CLOSED/CLOSED/CLOSED_OPEN (open interval/left open right closed/closed interval/left closed right open), tickSize: minimum price unit
      </td>
    </tr>

    <tr>
      <td>
        marginable
      </td>

      <td>
        true
      </td>

      <td>
        Whether margin trading is available
      </td>
    </tr>

    <tr>
      <td>
        shortable
      </td>

      <td>
        true
      </td>

      <td>
        Whether short selling is available
      </td>
    </tr>

    <tr>
      <td>
        longInitialMargin
      </td>

      <td>
        1
      </td>

      <td>
        Long initial margin
      </td>
    </tr>

    <tr>
      <td>
        longMaintenanceMargin
      </td>

      <td>
        1
      </td>

      <td>
        Long maintenance margin
      </td>
    </tr>

    <tr>
      <td>
        shortInitialMargin
      </td>

      <td>
        0.35
      </td>

      <td>
        Short initial margin ratio
      </td>
    </tr>

    <tr>
      <td>
        shortMaintenanceMargin
      </td>

      <td>
        0.3
      </td>

      <td>
        Short maintenance margin ratio (has value for prime accounts, no value for global account contracts)
      </td>
    </tr>

    <tr>
      <td>
        shortableCount
      </td>

      <td>
        10000000
      </td>

      <td>
        Available short quantity
      </td>
    </tr>

    <tr>
      <td>
        shortFeeRate
      </td>

      <td>
        0
      </td>

      <td>
        Short selling fee rate
      </td>
    </tr>

    <tr>
      <td>
        tradingClass
      </td>

      <td>
        LRN
      </td>

      <td>
        Contract trading class name
      </td>
    </tr>

    <tr>
      <td>
        tradeable
      </td>

      <td>
        true
      </td>

      <td>
        Whether tradeable (STK only)
      </td>
    </tr>

    <tr>
      <td>
        continuous
      </td>

      <td>
        false
      </td>

      <td>
        **Futures only**, whether continuous contract
      </td>
    </tr>

    <tr>
      <td>
        lastTradingDate
      </td>

      <td>
        2019-01-01
      </td>

      <td>
        **Futures only**, last trading date
      </td>
    </tr>

    <tr>
      <td>
        firstNoticeDate
      </td>

      <td>
        2019-01-01
      </td>

      <td>
        **Futures only**, first notice date. Long positions cannot be opened after first notice date. Existing long positions will be forcibly closed before first notice date (usually three trading days prior).
      </td>
    </tr>

    <tr>
      <td>
        lastBiddingCloseTime
      </td>

      <td>
        0
      </td>

      <td>
        **Futures only**, bidding close time
      </td>
    </tr>

    <tr>
      <td>
        isEtf
      </td>

      <td>
        false
      </td>

      <td>
        Whether it's an ETF
      </td>
    </tr>

    <tr>
      <td>
        etfLeverage
      </td>

      <td>
        0
      </td>

      <td>
        ETF leverage ratio, only exists when contract is an ETF
      </td>
    </tr>

    <tr>
      <td>
        supportOvernightTrading
      </td>

      <td>
        true
      </td>

      <td>
        Whether supports overnight trading (US stocks only)
      </td>
    </tr>
  </tbody>
</Table>

**Example**

```java
List<String> symbols = new ArrayList<>();
symbols.add("AAPL");
symbols.add("TSLA");
ContractsModel models = new ContractsModel(symbols, SecType.STK.name());
ContractsRequest contractsRequest = ContractsRequest.newRequest(models, "13810712");
ContractsResponse contractsResponse = client.execute(contractsRequest);
System.out.println("return contracts:" + JSONObject.toJSONString(contractsResponse));
```

**Return Example**

```json
{
    "code":0,
    "data":[
        {
            "currency":"USD",
            "etf":false,
            "identifier":"AAPL",
            "localSymbol":"AAPL",
            "market":"US",
            "multiplier":1,
            "name":"Apple Inc",
            "secType":"STK",
            "symbol":"AAPL",
            "tickSizes":[
                {
                    "begin":"0",
                    "end":"1",
                    "tickSize":0.0001,
                    "type":"CLOSED"
                },
                {
                    "begin":"1",
                    "end":"Infinity",
                    "tickSize":0.01,
                    "type":"OPEN"
                }
            ],
            "tradeable":true,
            "tradingClass":"AAPL"
        },
        {
            "currency":"USD",
            "etf":false,
            "identifier":"TSLA",
            "localSymbol":"TSLA",
            "market":"US",
            "multiplier":1,
            "name":"Tesla Motors",
            "secType":"STK",
            "symbol":"TSLA",
            "tickSizes":[
                {
                    "begin":"0",
                    "end":"1",
                    "tickSize":0.0001,
                    "type":"CLOSED"
                },
                {
                    "begin":"1",
                    "end":"Infinity",
                    "tickSize":0.01,
                    "type":"OPEN"
                }
            ],
            "tradeable":true,
            "tradingClass":"TSLA"
        }
    ],
    "message":"success",
    "sign":"Bv8H6BBfKOrMOhdJAanE0hwJiJAoKOk55/cTkJIVSmw9ENd2nmbeBI3cesqRgPq8bJ2dUBrYr+cqLVG65meXwbaFYyEenWlNyigl02IuJVoETgChuSoX1SZBTnafoVivCIj3neWG8BFdhaTNNXfBMbeSYf01+BqI6xYEc6KQxKc=",
    "success":true,
    "timestamp":1684912317872
}
```

***

## Get Options/Warrants/Bull Bear Certificate Contract List

**Corresponding Request Class: QuoteContractRequest**

**Input Parameters:**

| Parameter | Type   | Required | Description                                                                    |
| --------- | ------ | -------- | ------------------------------------------------------------------------------ |
| symbol    | string | Yes      | Stock symbol                                                                   |
| sec_type  | string | Yes      | Contract type (OPT: options, WAR: HK warrants, IOPT HK bull bear certificates) |
| expiry    | String | No       | Expiration date, format: yyyyMMdd, required if OPT                             |
| lang      | string | No       | Language support: en_US, zh_CN, zh_TW, default: en_US                          |

**Return Result:**

| Name       | Type   | Description                                                                            |
| ---------- | ------ | -------------------------------------------------------------------------------------- |
| symbol     | string | Stock symbol                                                                           |
| name       | string | Contract name                                                                          |
| exchange   | string | Exchange                                                                               |
| market     | string | Market                                                                                 |
| secType    | string | Contract type                                                                          |
| currency   | string | Currency                                                                               |
| expiry     | string | Expiration date (options, warrants, bull bear certificates, futures), 20171117         |
| right      | string | Option direction (options, warrants, bull bear certificates), PUT/CALL                 |
| strike     | string | Strike price                                                                           |
| multiplier | double | Multiplier, quantity per contract (options, warrants, bull bear certificates, futures) |

**Request Example:**

```java
QuoteContractResponse response = client.execute(QuoteContractRequest.newRequest("00700", SecType.WAR, "20211223"));
if (response.isSuccess()) {
  System.out.println(response.getContractItems());
} else {
  System.out.println("response error:" + response.getMessage());
}
```

**Response Example:**

```json
{
	"code": 0,
	"data": [{
		"items": [{
			"currency": "HKD",
			"exchange": "SEHK",
			"expiry": "20211223",
			"market": "HK",
			"multiplier": 50000.0,
			"name": "MSTENCT@EC2112B.C",
			"right": "CALL",
			"secType": "WAR",
			"strike": "719.38",
			"symbol": "13745"
		}, {
			"currency": "HKD",
			"exchange": "SEHK",
			"expiry": "20211223",
			"market": "HK",
			"multiplier": 5000.0,
			"name": "JPTENCT@EC2112A.C",
			"right": "CALL",
			"secType": "WAR",
			"strike": "900.5",
			"symbol": "13680"
		}],
		"secType": "WAR",
		"symbol": "00700"
	}],
	"message": "success",
	"sign": "bxQhZiWMsT9aSVTNtt2SXVeeh5w8Ypug/6UY3nL9N7LFKB1YxBVpQoKDJ4JloFojyb/CPCGT0fCXTxboDBTZvnA4stjbh1YqbNlz2lNqmHhpxYUKMdE+w2hFKVvoYMlMPCmsY5NqSQ3S/fsSzZrJyxBRPzZ+d+0qb7VSYw9yhho=",
	"success": true,
	"timestamp": 1637686550209
}
```