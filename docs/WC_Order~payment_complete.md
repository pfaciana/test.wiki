
# WC_Order::payment_complete
___
When a payment is complete this function is called.

### Description
___

```php
public payment_complete ( string $transaction_id = '' ) : bool
```

Most of the time this should mark an order as 'processing' so that admin can process/post the items. If the cart contains only downloadable items then the order is 'completed' since the admin needs to take no action. Stock levels are reduced at this point. Sales are also recorded for products. Finally, record the date of payment.

### Parameters
___
#### transaction_id
> **Optional.** *(string)* Optional transaction id to store in post meta.  **Default: ''**

### Returns
___
*(bool)* success


___

[Go back to WC_Order](WC_Order)