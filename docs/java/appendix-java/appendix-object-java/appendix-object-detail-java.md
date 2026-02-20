---
title: Objects
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
---
<a id="tiger-http-client" />

### TigerHttpClient HTTP Client

`com.tigerbrokers.stock.openapi.client.https.client.TigerHttpClient`

**Initialization Methods:**

1. Construct a user configuration object ClientConfig containing personal account and key information

```java
public class TigerOpenClientConfig {
  static {
    ClientConfig clientConfig = ClientConfig.DEFAULT_CONFIG;
    clientConfig.tigerId = "your tiger id";
    clientConfig.defaultAccount = "your account";
    clientConfig.privateKey = "you private key string";
    // clientConfig.secretKey = "xxxxxx";
    // clientConfig.setEnv(Env.SANDBOX);
  }
  public static ClientConfig getDefaultClientConfig() {
    return ClientConfig.DEFAULT_CONFIG;
  }
}
```

2. Initialize HttpClient using `com.tigerbrokers.stock.openapi.client.config.ClientConfig`

```java
private static TigerHttpClient client = TigerHttpClient.getInstance().clientConfig(TigerOpenClientConfig.getDefaultClientConfig());
```

<a id="web-socket-client" />

### WebSocketClient WebSocket Client

`com.tigerbrokers.stock.openapi.client.socket.WebSocketClient`

**Initialization Methods:**

1. Construct Authentication Class

Use `com.tigerbrokers.stock.openapi.client.config.ClientConfig` to construct the authentication class `com.tigerbrokers.stock.openapi.client.socket.ApiAuthentication`, and pass it when initializing WebSocketClient for identity verification.

Example:

```java
ClientConfig clientConfig = TigerOpenClientConfig.getDefaultClientConfig(); 
ApiAuthentication authentication = ApiAuthentication.build(clientConfig.tigerId, clientConfig.privateKey);
```

2. Construct WebSocket Client

```java
private static ClientConfig clientConfig = TigerOpenClientConfig.getDefaultClientConfig();
private static WebSocketClient client =
    WebSocketClient.getInstance().clientConfig(clientConfig).apiComposeCallback(new DefaultApiComposeCallback());
```