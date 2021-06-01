
# WC_Cart::add_to_cart
___
Add a product to the cart.

### Description
___

```php
public add_to_cart ( int $product_id = 0, int $quantity = 1, int $variation_id = 0, array $variation = [], array $cart_item_data = [] ) : string|bool
```

### Parameters
___
#### product_id
> **Optional.** *(int)* contains the id of the product to add to the cart.  **Default: 0**
#### quantity
> **Optional.** *(int)* contains the quantity of the item to add.  **Default: 1**
#### variation_id
> **Optional.** *(int)* ID of the variation being added to the cart.  **Default: 0**
#### variation
> **Optional.** *(array)* attribute values.  **Default: []**
#### cart_item_data
> **Optional.** *(array)* extra cart item data we want to pass into the item.  **Default: []**

### Returns
___
*(string|bool)* $cart_item_key

### Throws
___
<dl>
<dt>Exception</dt><dd>Plugins can throw an exception to prevent adding to cart.</dd>
</dl>



___

[Go back to WC_Cart](WC_Cart)