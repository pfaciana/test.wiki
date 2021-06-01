
# WC_Order::set_status
___
Set order status.

### Description
___

```php
public WC_Order,set_status ( $new_status, $note = '', $manual_update = FALSE, string $undefined = NULL, string $undefined = NULL, bool $undefined = NULL ) : array
```

### Parameters
___
#### new_status
> **Required.**
#### note
> **Optional.**   **Default: ''**
#### manual_update
> **Optional.**   **Default: FALSE**
#### undefined
> **Required.** *(string)* Status to change the order to. No internal wc- prefix is required.
#### undefined
> **Required.** *(string)* Optional note to add.
#### undefined
> **Required.** *(bool)* Is this a manual order status change?.

### Returns
___
*(array)*

### Changelog
___

|Version|Description|
|---|---|
|3.0.0|@since|
