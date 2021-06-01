
# WC_Cart::find_product_in_cart
___
Check if product is in the cart and return cart item key.

### Description
___

```php
public find_product_in_cart ( mixed $cart_id = FALSE ) : string
```

Cart item key will be unique based on the item and its properties, such as variations.

### Parameters
___
#### cart_id
> **Optional.** *(mixed)* id of product to find in the cart.  **Default: FALSE**

### Returns
___
*(string)* cart item key


___

[Go back to WC_Cart](WC_Cart)