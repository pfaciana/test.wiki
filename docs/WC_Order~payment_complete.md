
# WC_Order::payment_complete
___
When a payment is complete this function is called.

### Description
___

```php
public WC_Order,payment_complete ( $transaction_id = '', string $undefined = NULL ) : bool
```

Most of the time this should mark an order as 'processing' so that admin can process/post the items. If the cart contains only downloadable items then the order is 'completed' since the admin needs to take no action. Stock levels are reduced at this point. Sales are also recorded for products. Finally, record the date of payment.

### Parameters
___
#### transaction_id
> **Optional.**   **Default: ''**
#### undefined
> **Required.** *(string)* Optional transaction id to store in post meta.

### Returns
___
*(bool)* success