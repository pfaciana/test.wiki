
# WC_Order::get_tax_refunded_for_item
___
Get the refunded tax amount for a line item.

### Description
___

```php
public get_tax_refunded_for_item ( int $item_id, int $tax_id, string $item_type = 'line_item' ) : double
```

### Parameters
___
#### item_id
> **Required.** *(int)* ID of the item we're checking.
#### tax_id
> **Required.** *(int)* ID of the tax we're checking.
#### item_type
> **Optional.** *(string)* Type of the item we're checking, if not a line_item.  **Default: 'line_item'**

### Returns
___
*(double)*


___

[Go back to WC_Order](WC_Order)