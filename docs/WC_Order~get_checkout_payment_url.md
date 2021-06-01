
# WC_Order::get_checkout_payment_url
___
Generates a URL so that a customer can pay for their (unpaid - pending) order. Pass 'true' for the checkout version which doesn't offer gateway choices.

### Description
___

```php
public WC_Order,get_checkout_payment_url ( $on_checkout = FALSE, bool $undefined = NULL ) : string
```

### Parameters
___
#### on_checkout
> **Optional.**   **Default: FALSE**
#### undefined
> **Required.** *(bool)* If on checkout.

### Returns
___
*(string)*