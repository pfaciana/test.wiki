
# wc_get_product_class
___
Retrieves the classes for the post div as an array.

### Description
___

```php
wc_get_product_class ( string|array $class = '', int|WP_Post|WC_Product $product_id = NULL ) : array
```

This method is clone from WordPress's get_post_class(), allowing removing taxonomies.

### Parameters
___
#### class
> **Optional.** *(string|array)* One or more classes to add to the class list.  **Default: ''**
#### product_id
> **Required.** *(int|WP_Post|WC_Product)* Product ID or product object.

### Returns
___
*(array)*

### Changelog
___

|Version|Description|
|---|---|
|3.4.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)