
# WC_Order::get_total_refunded_for_item
___
Get the refunded amount for a line item.

### Description
___

```php
public WC_Order,get_total_refunded_for_item ( $item_id, $item_type = 'line_item', int $undefined = NULL, string $undefined = NULL ) : int
```

### Parameters
___
#### item_id
> **Required.**
#### item_type
> **Optional.**   **Default: 'line_item'**
#### undefined
> **Required.** *(int)* ID of the item we're checking.
#### undefined
> **Required.** *(string)* Type of the item we're checking, if not a line_item.

### Returns
___
*(int)*