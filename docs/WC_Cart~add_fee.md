
# WC_Cart::add_fee
___
Add additional fee to the cart.

### Description
___

```php
public add_fee ( string $name, float $amount, bool $taxable = FALSE, string $tax_class = '' )
```

This method should be called on a callback attached to the woocommerce_cart_calculate_fees action during cart/checkout. Fees do not persist.

### Parameters
___
#### name
> **Required.** *(string)* Unique name for the fee. Multiple fees of the same name cannot be added.
#### amount
> **Required.** *(float)* Fee amount (do not enter negative amounts).
#### taxable
> **Optional.** *(bool)* Is the fee taxable?  **Default: FALSE**
#### tax_class
> **Optional.** *(string)* The tax class for the fee if taxable. A blank string is standard tax class.  **Default: ''**

### Usage
___
#### Uses
* [WC_Cart_Fees::add_fee](false)



___

[Go back to WC_Cart](WC_Cart)