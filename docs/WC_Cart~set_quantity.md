
# WC_Cart::set_quantity
___
Set the quantity for an item in the cart.

### Description
___

```php
public set_quantity ( string $cart_item_key, int $quantity = 1, bool $refresh_totals = TRUE ) : bool
```

### Parameters
___
#### cart_item_key
> **Required.** *(string)* contains the id of the cart item.
#### quantity
> **Optional.** *(int)* contains the quantity of the item.  **Default: 1**
#### refresh_totals
> **Optional.** *(bool)* whether or not to calculate totals after setting the new qty.  **Default: TRUE**

### Returns
___
*(bool)*


___

[Go back to WC_Cart](WC_Cart)