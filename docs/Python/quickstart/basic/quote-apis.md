---
title: Quote APIs [TO DELETE]
deprecated: false
hidden: false
metadata:
  robots: index
---
## Executable Sample

The following is a sample implementation that calls TradeUP OpenAPI to actively query stock market data. The subsequent examples demonstrate how to call OpenAPI for trading and subscribing to market data.

In addition to the basic functionalities mentioned above, OpenAPI also supports querying and trading different instruments in the US market, as well as other complex requests. For other interfaces and requests supported by OpenAPI, please read the documentation after this Quick Start guide.

```python Quote API Sample
from tigeropen.common.consts import (Language,        # Language
                                Market,           # Market
                                BarPeriod,        # K-line period
                                QuoteRight)       # Dividend adjustment type
from tigeropen.tiger_open_config import TigerOpenClientConfig
from tigeropen.common.util.signature_utils import read_private_key
from tigeropen.quote.quote_client import QuoteClient
from tigeropen.tiger_open_config import TigerOpenClientConfig

client_config = TigerOpenClientConfig(props_path='/path/to/your/properties/file/')
# Another method 
# def get_client_config():
#    client_config = TigerOpenClientConfig()
#    # If it's a Windows system, add 'r' before the path string to prevent escape characters, e.g., read_private_key(r'C:\Users\admin\tiger.pem')
#    client_config.private_key = read_private_key('Fill in the path of the private key PEM file')
#    client_config.tiger_id = 'Replace with tiger id'
#    client_config.account = 'Replace with account, recommend using paper trading account'
#    client_config.language = Language.zh_CN  # Optional, defaults to English if not filled
#    # client_config.timezone = 'US/Eastern' # Optional timezone setting
#    return client_config
# Call the function defined above to generate the user configuration ClientConfig object
# client_config = get_client_config()

# Then pass in the configuration parameter object to initialize QuoteClient
quote_client = QuoteClient(client_config)

# After completing initialization, you can call quote_client methods to use the QuoteClient object's get_stock_brief method to query stock market data

# Call API to query stock market data
stock_price = quote_client.get_stock_briefs(['00700'])

# The market data query function will return a pandas.DataFrame object containing the current market snapshot, see return example. For specific field meanings, refer to the get_stock_briefs method description
print(stock_price)
```

```Text Quote API Sample Return
  symbol  ask_price  ask_size  bid_price  bid_size  pre_close  latest_price  \
0  00700      326.4     15300      326.2     26100     321.80         326.4   

     latest_time    volume    open    high     low  status  
0  1547516984730   2593802  325.00  326.80  323.20  NORMAL 
```

## Quote APIs

### General

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Method
      </th>

      <th>
        Description
      </th>

      <th>
        Parameters
      </th>

      <th>
        Response
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        grab_quote_permission
      </td>

      <td>
        Set the current device as the primary to receive quote data when using the same ID across multiple devices. Required only when switching devices.
      </td>

      <td>
        market (enum: Market.ALL)
        <span style={{color:'#969696'}}>lang (enum, optional)</span>
      </td>

      <td>
        market (string)
        expire_at (long)
      </td>
    </tr>

    <tr>
      <td>
        get_quote_permission
      </td>

      <td>
        Retrieve the current quote permissions. Return a list of permission maps. If empty, the permission may have been taken by another device.
      </td>

      <td>
        None
      </td>

      <td>
        list: name (string)
        expire_at (long)
      </td>
    </tr>

    <tr>
      <td>
        get_kline_quota
      </td>

      <td>
        Query the used and remaining symbol historical K-line quota by user level, covering stocks, and stock-related options.
      </td>

      <td>
        <span style={{color:'#969696'}}>with_details (boolean, optional)</span>
      </td>

      <td>
        used (integer)
        remain (integer)
        method (string)
        details (array)
      </td>
    </tr>
  </tbody>
</Table>

### Stock Quote

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Method
      </th>

      <th>
        Description
      </th>

      <th>
        Parameters
      </th>

      <th>
        Response
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        get_market_status
      </td>

      <td>
        Retrieve the current trading status of specified markets, including whether they are open or closed, trading hours, and any special market conditions, or holidays that may affect trading activities.
      </td>

      <td>
        market (enum: Market.ALL)
        lang (enum, optional)
      </td>

      <td>
        market (string)
        trading_status (string)
        status (string)
        open_time (datetime)
      </td>
    </tr>

    <tr>
      <td>
        get_trading_calendar
      </td>

      <td>
        Provide the trading calendar for specified exchanges, including market open/close dates, holidays, and special trading sessions, helping traders plan their activities around market schedules.
      </td>
      <td>
        market (enum)
        <span style={{color:'#969696'}}>begin_date (string, optional)</span>
        <span style={{color:'#969696'}}>end_date (string, optional)</span>
      </td>

      <td>
        date (string)

        type (string: TRADING/EARLY_CLOSE)
      </td>
    </tr>
  </tbody>
</Table>

<br />