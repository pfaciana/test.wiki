
# WC_Order::get_cancel_order_url_raw
___
Generates a raw (unescaped) cancel-order URL for use by payment gateways.

### Description
___

```php
public WC_Order,get_cancel_order_url_raw ( $redirect = '', string $undefined = NULL ) : string
```

### Parameters
___
#### redirect
> **Optional.**   **Default: ''**
#### undefined
> **Required.** *(string)* Redirect URL.

### Returns
___
*(string)* The unescaped cancel-order URL.