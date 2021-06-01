
# WC_Cart::check_customer_coupons
___
Check for user coupons (now that we have billing email). If a coupon is invalid, add an error.

### Description
___

```php
public check_customer_coupons ( array $posted )
```

Checks two types of coupons: 1. Where a list of customer emails are set (limits coupon usage to those defined). 2. Where a usage_limit_per_user is set (limits coupon usage to a number based on user ID and email).

### Parameters
___
#### posted
> **Required.** *(array)* Post data.


___

[Go back to WC_Cart](WC_Cart)