
# _config_wp_siteurl
___
Retrieve the WordPress site URL.

### Description
___

```php
_config_wp_siteurl ( string $url = '' ) : string
```

If the constant named 'WP_SITEURL' is defined, then the value in that constant will always be returned. This can be used for debugging a site on your localhost while not having to change the database to your URL.

### Parameters
___
#### url
> **Optional.** *(string)* URL to set the WordPress site location.  **Default: ''**

### Returns
___
*(string)* The WordPress Site URL.

### See Also
___
* WP_SITEURL


### Changelog
___

|Version|Description|
|---|---|
|2.2.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)