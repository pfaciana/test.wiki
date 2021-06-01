
# wp_referer_field
___
Retrieve or display referer hidden field for forms.

### Description
___

```php
wp_referer_field ( bool $echo = TRUE ) : string
```

The referer link is the current Request URI from the server super global. The input name is '_wp_http_referer', in case you wanted to check manually.

### Parameters
___
#### echo
> **Optional.** *(bool)* Whether to echo or return the referer field.  **Default: TRUE**

### Returns
___
*(string)* Referer field HTML markup.

### Changelog
___

|Version|Description|
|---|---|
|2.0.4|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)