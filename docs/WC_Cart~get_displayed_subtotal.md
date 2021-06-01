
# WC_Cart::get_displayed_subtotal
___
Determines the value that the customer spent and the subtotal displayed, used for things like coupon validation.

### Description
___

```php
public get_displayed_subtotal (  ) : string
```

Since the coupon lines are displayed based on the TAX DISPLAY value of cart, this is used to determine the spend.

If cart totals are shown including tax, use the subtotal. If cart totals are shown excluding tax, use the subtotal ex tax (tax is shown after coupons).

### Returns
___
*(string)*

### Changelog
___

|Version|Description|
|---|---|
|2.6.0|@since|



___

[Go back to WC_Cart](WC_Cart)