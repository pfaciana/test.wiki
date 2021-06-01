
# WC_Cart::find_product_in_cart
___
Check if product is in the cart and return cart item key.

### Description
___

```php
public WC_Cart,find_product_in_cart ( $cart_id = FALSE, mixed $undefined = NULL ) : string
```

Cart item key will be unique based on the item and its properties, such as variations.

### Parameters
___
#### cart_id
> **Optional.**   **Default: FALSE**
#### undefined
> **Required.** *(mixed)* id of product to find in the cart.

### Returns
___
*(string)* cart item key