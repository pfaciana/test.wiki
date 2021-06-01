
# wc_get_permalink_structure
___
Get permalink settings for things like products and taxonomies.

### Description
___

```php
wc_get_permalink_structure (  ) : array
```

As of 3.3.0, the permalink settings are stored to the option instead of being blank and inheritting from the locale. This speeds up page loading times by negating the need to switch locales on each page load.

This is more inline with WP core behavior which does not localize slugs.

### Returns
___
*(array)*

### Changelog
___

|Version|Description|
|---|---|
|3.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)