
# WC_Order::update_status
___
Updates status of order immediately.

### Description
___

```php
public update_status ( string $new_status, string $note = '', bool $manual = FALSE ) : bool
```

### Parameters
___
#### new_status
> **Required.** *(string)* Status to change the order to. No internal wc- prefix is required.
#### note
> **Optional.** *(string)* Optional note to add.  **Default: ''**
#### manual
> **Optional.** *(bool)* Is this a manual order status change?.  **Default: FALSE**

### Returns
___
*(bool)*

### Usage
___
#### Uses
* [WC_Order::set_status](false)



___

[Go back to WC_Order](WC_Order)