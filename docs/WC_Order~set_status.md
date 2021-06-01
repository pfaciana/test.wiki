
# WC_Order::set_status
___
Set order status.

### Description
___

```php
public set_status ( string $new_status, string $note = '', bool $manual_update = FALSE ) : array
```

### Parameters
___
#### new_status
> **Required.** *(string)* Status to change the order to. No internal wc- prefix is required.
#### note
> **Optional.** *(string)* Optional note to add.  **Default: ''**
#### manual_update
> **Optional.** *(bool)* Is this a manual order status change?.  **Default: FALSE**

### Returns
___
*(array)*

### Changelog
___

|Version|Description|
|---|---|
|3.0.0|@since|



___

[Go back to WC_Order](WC_Order)