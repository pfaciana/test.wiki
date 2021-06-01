
# WC_Order::get_tax_refunded_for_item
___
Get the refunded tax amount for a line item.

### Description
___

```php
public WC_Order,get_tax_refunded_for_item ( $item_id, $tax_id, $item_type = 'line_item', int $undefined = NULL, int $undefined = NULL, string $undefined = NULL ) : double
```

### Parameters
___
#### item_id
> **Required.**
#### tax_id
> **Required.**
#### item_type
> **Optional.**   **Default: 'line_item'**
#### undefined
> **Required.** *(int)* ID of the item we're checking.
#### undefined
> **Required.** *(int)* ID of the tax we're checking.
#### undefined
> **Required.** *(string)* Type of the item we're checking, if not a line_item.

### Returns
___
*(double)*