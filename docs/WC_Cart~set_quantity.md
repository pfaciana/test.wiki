
# WC_Cart::set_quantity
___
Set the quantity for an item in the cart.

### Description
___

```php
public WC_Cart,set_quantity ( $cart_item_key, $quantity = 1, $refresh_totals = TRUE, string $undefined = NULL, int $undefined = NULL, bool $undefined = NULL ) : bool
```

### Parameters
___
#### cart_item_key
> **Required.**
#### quantity
> **Optional.**   **Default: 1**
#### refresh_totals
> **Optional.**   **Default: TRUE**
#### undefined
> **Required.** *(string)* contains the id of the cart item.
#### undefined
> **Required.** *(int)* contains the quantity of the item.
#### undefined
> **Required.** *(bool)* whether or not to calculate totals after setting the new qty.

### Returns
___
*(bool)*