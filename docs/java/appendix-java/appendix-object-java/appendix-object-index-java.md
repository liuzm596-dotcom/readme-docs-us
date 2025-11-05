---
title: Object List
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
---
<a id="object-list" />

## Object List

This section contains supplementary explanations of some important common objects, with the following object list:

Client

| Object                                                                     | Basic Function                  |
| ---------------------------------------------------------------------- | --------------------- |
| [TigerHttpClient](/docs/appendix-object-detail-java#tiger-http-client) | HTTP client responsible for sending trading and market data requests |
| [WebSocketClient](/docs/appendix-object-detail-java#web-socket-client) | WebSocket client responsible for handling subscription requests |

<a id="objects" />

## Common Objects

**Constants**
Reference Path `com.tigerbrokers.stock.openapi.client.constant` [source](https://github.com/tigerfintech/openapi-java-sdk/tree/master/src/main/java/com/tigerbrokers/stock/openapi/client/constant)

| Name                | Description      |
| ----------------- | ------- |
| MethodName        | API Request Methods |
| OrderChangeKey    | Order Push Fields  |
| PositionChangeKey | Position Push Fields  |
| AssetChangeKey    | Asset Push Fields  |

**HTTP Request Related Objects**
Reference Path `com.tigerbrokers.stock.openapi.client.https` [source](https://github.com/tigerfintech/openapi-java-sdk/tree/master/src/main/java/com/tigerbrokers/stock/openapi/client/https)

| Name                     | Description        |
| ---------------------- | --------- |
| client.TigerHttpClient | HTTP Request Client |
| domain                 | Returned Business Data Objects |
| request                | Encapsulated Request Objects   |
| response               | Encapsulated Response Objects   |

**Long Connection Related**
Reference Path `com.tigerbrokers.stock.openapi.client.socket` [source](https://github.com/tigerfintech/openapi-java-sdk/tree/master/src/main/java/com/tigerbrokers/stock/openapi/client/socket)

| Name                 | Description     |
| ------------------ | ------ |
| ApiComposeCallback | Callback Interface Class  |
| WebSocketClient    | Long Connection Client |

**Enums, Data Structures**
Reference Path `com.tigerbrokers.stock.openapi.client.struct` [source](https://github.com/tigerfintech/openapi-java-sdk/tree/master/src/main/java/com/tigerbrokers/stock/openapi/client/struct)

**Utility Classes**
Reference Path `com.tigerbrokers.stock.openapi.client.util` [source](https://github.com/tigerfintech/openapi-java-sdk/tree/master/src/main/java/com/tigerbrokers/stock/openapi/client/util)