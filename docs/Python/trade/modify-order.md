---
title: Cancel or Modify Orders ✓
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
---
## cancel_order Cancel Order

`TradeClient.cancel_order(account=None, id=None, order_id=None)`

**Description**

Cancel a previously submitted order.
Order cancellation, like order placement, is processed asynchronously. Calling this method confirms that the cancellation request has been successfully sent, but the final cancellation result will be handled asynchronously by the system.

After submitting an order via `TradeClient.place_order`, the order may transition through several states depending on market and system conditions:

* Orders that are fully filled or rejected cannot be canceled
* Only orders in submitted or partially filled states are eligible for cancellation

For details on possible order states, please refer to [TradeClient.get_order](/docs/orderinfo#get_orders).

To cancel multiple orders, use`TradeClient.get_open_orders` to retrieve all pending orders, then submit cancellation requests individually. If an order has already been submitted for cancellation, do not resend the request. After issuing a cancellation request, wait briefly and re-query open orders to confirm the updated status.

**Parameters**

| Parameter | Type | Required | Description                                                                                                   |
| --------- | ---- | -------- | ------------------------------------------------------------------------------------------------------------- |
| account   | str  | No       | Account ID. If not provided, the default account from `client_config` is used                                 |
| id        | int  | Yes      | Global order ID. Recommended for order cancellation. Obtain this value from `Order.id` after placing an order |
| order_id  | int  | No       | Local order ID. Obtain this value from `Order.order_id`                                                       |

**Example**

```python
from tigeropen.trade.trade_client import TradeClient
from tigeropen.tiger_open_config import TigerOpenClientConfig
client_config = TigerOpenClientConfig(props_path='/path/to/your/properties/file/')

trade_client = TradeClient(client_config)

# Assuming order id is 26731241425469440
trade_client.cancel_order(id=26731241425469440)
```

***

## modify_order Modify Order

```python
TradeClient.modify_order(
    order,
    quantity=None,
    limit_price=None,
    aux_price=None,
    trail_stop_price=None,
    trailing_percent=None,
    percent_offset=None,
    time_in_force=None,
    outside_rth=None,
    **kwargs
)
```

**Description**

Modify an existing, submitted order.

> **Note: Order type cannot be changed.** Only the fields listed below can be modified, and field availability depends on the original order type.

**Parameters**

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Parameter
      </th>

      <th>
        Type
      </th>

      <th>
        Required
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        order
      </td>

      <td>
        Order
      </td>

      <td>
        Yes
      </td>

      <td>
        The Order object to be modified (`tigeropen.trade.domain.order.Order`)
      </td>
    </tr>

    <tr>
      <td>
        quantity
      </td>

      <td>
        int
      </td>

      <td>
        No
      </td>

      <td>
        Updated order quantity
      </td>
    </tr>

    <tr>
      <td>
        limit_price
      </td>

      <td>
        float
      </td>

      <td>
        No
      </td>

      <td>
        Updated limit price.  
        **Required when the order type is `LMT`, `STP_LMT`**
      </td>
    </tr>

    <tr>
      <td>
        aux_price
      </td>

      <td>
        float
      </td>

      <td>
        No
      </td>

      <td>
        Auxiliary price:

        * Trigger price for stop-limit orders
        * Price difference for trailing-stop orders

        **Required when the order type is `LMT`, `STP_LMT`**
      </td>
    </tr>

    <tr>
      <td>
        trail_stop_price
      </td>

      <td>
        float
      </td>

      <td>
        No
      </td>

      <td>
        Stop price that triggers a trailing stop order.
        **Required when order_type is `TRAIL`**
      </td>
    </tr>

    <tr>
      <td>
        trailing_percent
      </td>

      <td>
        float
      </td>

      <td>
        No
      </td>

      <td>
        Trailing stop percentage. Used only for `TRAIL `orders.
        **Mutually exclusive with aux_price**
      </td>
    </tr>

    <tr>
      <td>
        percent_offset
      </td>

      <td>
        float
      </td>

      <td>
        No
      </td>

      <td>
        Percentage offset for order price calculation (if supported by the order type)
      </td>
    </tr>

    <tr>
      <td>
        time_in_force
      </td>

      <td>
        str
      </td>

      <td>
        No
      </td>

      <td>
        Order validity period

        * `DAY `— valid for the current trading day
        * `GTC `— good until canceled

        Defaults to `DAY`
      </td>
    </tr>

    <tr>
      <td>
        outside_rth
      </td>

      <td>
        bool
      </td>

      <td>
        No
      </td>

      <td>
        Whether to allow pre‑market and after‑hours trading (US stocks only)
      </td>
    </tr>
  </tbody>
</Table>

**Example**

```python
from tigeropen.trade.trade_client import TradeClient
from tigeropen.tiger_open_config import TigerOpenClientConfig
client_config = TigerOpenClientConfig(props_path='/path/to/your/properties/file/')

trade_client = TradeClient(client_config)

# Assuming order id is: 26731241425469440
order = trade_client.get_order(id=26731241425469440)
trade_client.modify_order(order, quantity=2, limit_price=105.0)
```
