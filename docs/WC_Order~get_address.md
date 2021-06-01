
# WC_Order::get_address
___
Returns the requested address in raw, non-formatted way. Note: Merges raw data with get_prop data so changes are returned too.

### Description
___

```php
public WC_Order,get_address ( $type = 'billing', string $undefined = NULL ) : array
```

### Parameters
___
#### type
> **Optional.**   **Default: 'billing'**
#### undefined
> **Required.** *(string)* Billing or shipping. Anything else besides 'billing' will return shipping address.

### Returns
___
*(array)* The stored address after filter.

### Changelog
___

|Version|Description|
|---|---|
|2.4.0|@since|
