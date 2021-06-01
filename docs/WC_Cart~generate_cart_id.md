
# WC_Cart::generate_cart_id
___
Generate a unique ID for the cart item being added.

### Description
___

```php
public WC_Cart,generate_cart_id ( $product_id, $variation_id = 0, $variation = [], $cart_item_data = [], int $undefined = NULL, int $undefined = NULL, array $undefined = NULL, array $undefined = NULL ) : string
```

### Parameters
___
#### product_id
> **Required.**
#### variation_id
> **Optional.**   **Default: 0**
#### variation
> **Optional.**   **Default: []**
#### cart_item_data
> **Optional.**   **Default: []**
#### undefined
> **Required.** *(int)* - id of the product the key is being generated for.
#### undefined
> **Required.** *(int)* of the product the key is being generated for.
#### undefined
> **Required.** *(array)* data for the cart item.
#### undefined
> **Required.** *(array)* other cart item data passed which affects this items uniqueness in the cart.

### Returns
___
*(string)* cart item key