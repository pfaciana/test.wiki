
# WC_Cart::get_product_subtotal
___
Get the product row subtotal.

### Description
___

```php
public WC_Cart,get_product_subtotal ( $product, $quantity, WC_Product $undefined, int $undefined ) : string
```

Gets the tax etc to avoid rounding issues.

When on the checkout (review order), this will get the subtotal based on the customer's tax rate rather than the base rate.

### Parameters
___
#### product
> **Required.**
#### quantity
> **Required.**
#### undefined
> **Required.** *(WC_Product)* Product object.
#### undefined
> **Required.** *(int)* Quantity being purchased.

### Returns
___
*(string)* formatted price