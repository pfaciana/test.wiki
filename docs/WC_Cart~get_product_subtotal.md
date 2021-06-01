
# WC_Cart::get_product_subtotal
___
Get the product row subtotal.

### Description
___

```php
public get_product_subtotal ( WC_Product $product, int $quantity ) : string
```

Gets the tax etc to avoid rounding issues.

When on the checkout (review order), this will get the subtotal based on the customer's tax rate rather than the base rate.

### Parameters
___
#### product
> **Required.** *(WC_Product)* Product object.
#### quantity
> **Required.** *(int)* Quantity being purchased.

### Returns
___
*(string)* formatted price


___

[Go back to WC_Cart](WC_Cart)