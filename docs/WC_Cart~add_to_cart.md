
# WC_Cart::add_to_cart
___
Add a product to the cart.

### Description
___

```php
public WC_Cart,add_to_cart ( $product_id = 0, $quantity = 1, $variation_id = 0, $variation = [], $cart_item_data = [], int $undefined = NULL, int $undefined = NULL, int $undefined = NULL, array $undefined = NULL, array $undefined = NULL ) : string|bool
```

### Parameters
___
#### product_id
> **Optional.**   **Default: 0**
#### quantity
> **Optional.**   **Default: 1**
#### variation_id
> **Optional.**   **Default: 0**
#### variation
> **Optional.**   **Default: []**
#### cart_item_data
> **Optional.**   **Default: []**
#### undefined
> **Required.** *(int)* contains the id of the product to add to the cart.
#### undefined
> **Required.** *(int)* contains the quantity of the item to add.
#### undefined
> **Required.** *(int)* ID of the variation being added to the cart.
#### undefined
> **Required.** *(array)* attribute values.
#### undefined
> **Required.** *(array)* extra cart item data we want to pass into the item.

### Returns
___
*(string|bool)* $cart_item_key

### Throws
___
<dl>
<dt>Exception</dt><dd>Plugins can throw an exception to prevent adding to cart.</dd>
</dl>
