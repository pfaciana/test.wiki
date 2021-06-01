
# wp_original_referer_field
___
Retrieve or display original referer hidden field for forms.

### Description
___

```php
wp_original_referer_field ( bool $echo = TRUE, string $jump_back_to = 'current' ) : string
```

The input name is '_wp_original_http_referer' and will be either the same value of wp_referer_field(), if that was posted already or it will be the current page, if it doesn't exist.

### Parameters
___
#### echo
> **Optional.** *(bool)* Whether to echo the original http referer.  **Default: TRUE**
#### jump_back_to
> **Optional.** *(string)* Can be 'previous' or page you want to jump back to.  **Default: 'current'**

### Returns
___
*(string)* Original referer field.

### Changelog
___

|Version|Description|
|---|---|
|2.0.4|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)