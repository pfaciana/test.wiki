
# WC_Cart::generate_cart_id
___
Generate a unique ID for the cart item being added.

### Description
___

```php
public generate_cart_id ( int $product_id, int $variation_id = 0, array $variation = [], array $cart_item_data = [] ) : string
```

### Parameters
___
#### product_id
> **Required.** *(int)* - id of the product the key is being generated for.
#### variation_id
> **Optional.** *(int)* of the product the key is being generated for.  **Default: 0**
#### variation
> **Optional.** *(array)* data for the cart item.  **Default: []**
#### cart_item_data
> **Optional.** *(array)* other cart item data passed which affects this items uniqueness in the cart.  **Default: []**

### Returns
___
*(string)* cart item key


___

[Go back to WC_Cart](WC_Cart)