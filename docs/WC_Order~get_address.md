
# WC_Order::get_address
___
Returns the requested address in raw, non-formatted way. Note: Merges raw data with get_prop data so changes are returned too.

### Description
___

```php
public get_address ( string $type = 'billing' ) : array
```

### Parameters
___
#### type
> **Optional.** *(string)* Billing or shipping. Anything else besides 'billing' will return shipping address.  **Default: 'billing'**

### Returns
___
*(array)* The stored address after filter.

### Changelog
___

|Version|Description|
|---|---|
|2.4.0|@since|



___

[Go back to WC_Order](WC_Order)