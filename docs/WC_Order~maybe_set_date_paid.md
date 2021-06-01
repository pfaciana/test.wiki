
# WC_Order::maybe_set_date_paid
___
Maybe set date paid.

### Description
___

```php
public maybe_set_date_paid (  )
```

Sets the date paid variable when transitioning to the payment complete order status. This is either processing or completed. This is not filtered to avoid infinite loops e.g. if loading an order via the filter.

Date paid is set once in this manner - only when it is not already set. This ensures the data exists even if a gateway does not use the `payment_complete` method.

### Changelog
___

|Version|Description|
|---|---|
|3.0.0|@since|



___

[Go back to WC_Order](WC_Order)