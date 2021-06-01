
# WC_Cart::add_fee
___
Add additional fee to the cart.

### Description
___

```php
public WC_Cart,add_fee ( $name, $amount, $taxable = FALSE, $tax_class = '', string $undefined = NULL, float $undefined = NULL, bool $undefined = NULL, string $undefined = NULL )
```

This method should be called on a callback attached to the woocommerce_cart_calculate_fees action during cart/checkout. Fees do not persist.

### Parameters
___
#### name
> **Required.**
#### amount
> **Required.**
#### taxable
> **Optional.**   **Default: FALSE**
#### tax_class
> **Optional.**   **Default: ''**
#### undefined
> **Required.** *(string)* Unique name for the fee. Multiple fees of the same name cannot be added.
#### undefined
> **Required.** *(float)* Fee amount (do not enter negative amounts).
#### undefined
> **Required.** *(bool)* Is the fee taxable?  **Default: FALSE**
#### undefined
> **Required.** *(string)* The tax class for the fee if taxable. A blank string is standard tax class.  **Default: ''**

### Usage
___
#### Uses
* [WC_Cart_Fees::add_fee](false)
