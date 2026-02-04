---
title: Cancel or Modify Orders - IY in progress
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

| Parameter        | Type  | Required | Description                                                                                                                                          |
| ---------------- | ----- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| order            | Order | Yes      | The Order object to be modified (tigeropen.trade.domain.order.Order)                                                                                 |
| quantity         | int   | No       | Modified order quantity                                                                                                                              |
| limit_price      | float | No       | Modified limit price, **required when order_type is LMT, STP, STP_LMT**                                                                              |
| aux_price        | float | No       | For stop limit orders, represents trigger price; for trailing stop orders, represents price difference. **Required when order_type is STP, STP_LMT** |
| trail_stop_price | float | No       | **Required when order_type is TRAIL**, the price that triggers the stop loss order                                                                   |
| trailing_percent | float | No       | Trailing stop order percentage, **when order_type is TRAIL, aux_price and trailing_percent are mutually exclusive**                                  |
| time_in_force    | str   | No       | Order validity period, can only be 'DAY' (valid for the day) or 'GTC' (valid until canceled), defaults to 'DAY'                                      |
| outside_rth      | bool  | No       | Whether to allow pre-market and after-hours trading (US stocks only)                                                                                 |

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
