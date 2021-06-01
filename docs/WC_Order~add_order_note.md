
# WC_Order::add_order_note
___
Adds a note (comment) to the order. Order must exist.

### Description
___

```php
public add_order_note ( string $note, int $is_customer_note = 0, bool $added_by_user = FALSE ) : int
```

### Parameters
___
#### note
> **Required.** *(string)* Note to add.
#### is_customer_note
> **Optional.** *(int)* Is this a note for the customer?.  **Default: 0**
#### added_by_user
> **Optional.** *(bool)* Was the note added by a user?.  **Default: FALSE**

### Returns
___
*(int)* Comment ID.


___

[Go back to WC_Order](WC_Order)