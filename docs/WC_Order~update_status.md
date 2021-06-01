
# WC_Order::update_status
___
Updates status of order immediately.

### Description
___

```php
public WC_Order,update_status ( $new_status, $note = '', $manual = FALSE, string $undefined = NULL, string $undefined = NULL, bool $undefined = NULL ) : bool
```

### Parameters
___
#### new_status
> **Required.**
#### note
> **Optional.**   **Default: ''**
#### manual
> **Optional.**   **Default: FALSE**
#### undefined
> **Required.** *(string)* Status to change the order to. No internal wc- prefix is required.
#### undefined
> **Required.** *(string)* Optional note to add.
#### undefined
> **Required.** *(bool)* Is this a manual order status change?.

### Returns
___
*(bool)*

### Usage
___
#### Uses
* [WC_Order::set_status](false)
