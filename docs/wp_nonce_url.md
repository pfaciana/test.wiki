
# wp_nonce_url
___
Retrieve URL with nonce added to URL query.

### Description
___

```php
wp_nonce_url ( string $actionurl, int|string $action = -1, string $name = '_wpnonce' ) : string
```

### Parameters
___
#### actionurl
> **Required.** *(string)* URL to add nonce action.
#### action
> **Optional.** *(int|string)* Nonce action name.  **Default: -1**
#### name
> **Optional.** *(string)* Nonce name.  **Default: '_wpnonce'**

### Returns
___
*(string)* Escaped URL with nonce action added.

### Changelog
___

|Version|Description|
|---|---|
|2.0.4|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)