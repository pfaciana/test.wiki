
# WC_Cart::get_shipping_packages
___
Get packages to calculate shipping for.

### Description
___

```php
public get_shipping_packages (  ) : array
```

This lets us calculate costs for carts that are shipped to multiple locations.

Shipping methods are responsible for looping through these packages.

By default we pass the cart itself as a package - plugins can change this. through the filter and break it up.

### Returns
___
*(array)* of cart items

### Changelog
___

|Version|Description|
|---|---|
|1.5.4|@since|



___

[Go back to WC_Cart](WC_Cart)