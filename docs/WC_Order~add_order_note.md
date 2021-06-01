
# WC_Order::add_order_note
___
Adds a note (comment) to the order. Order must exist.

### Description
___

```php
public WC_Order,add_order_note ( $note, $is_customer_note = 0, $added_by_user = FALSE, string $undefined = NULL, int $undefined = NULL, bool $undefined = NULL ) : int
```

### Parameters
___
#### note
> **Required.**
#### is_customer_note
> **Optional.**   **Default: 0**
#### added_by_user
> **Optional.**   **Default: FALSE**
#### undefined
> **Required.** *(string)* Note to add.
#### undefined
> **Required.** *(int)* Is this a note for the customer?.
#### undefined
> **Required.** *(bool)* Was the note added by a user?.

### Returns
___
*(int)* Comment ID.