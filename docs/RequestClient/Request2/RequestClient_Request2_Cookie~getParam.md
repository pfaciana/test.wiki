
# \RequestClient\Request2\Cookie::getParam
___
Get a cookie details by key

### Description
___

```php
public getParam ( string $key, bool $raw = FALSE ) : mixed
```

Keys with empty values return TRUE !!ex: 'cookieKey=cookieValue;Secure' <-- Secure is TRUE

Keys that do not exist return NULL !!ex: 'cookieKey=cookieValue' <-- Secure is NULL

'Secure' will return FALSE if the 'Secure' key is defined, but the url is not Secure !!ex: 'cookieKey=cookieValue;Secure', 'http://some-url.com' <-- Not Secure, Secure is FALSE

The 'Domain' key will override the current url inputted !!ex: 'cookieKey=cookieValue;Domain=some-site.com', 'http://subdomain.some-url.com' <-- Domain is 'some-site.com'

### Parameters
___
#### key
> **Required.** *(string)* Cookie key to retrieve
#### raw
> **Optional.** *(bool)* Preserves input type  **Default: '`FALSE`. Use `TRUE` when you want to return unix time for `Expires`'**

### Returns
___
*(mixed)* The value for `$key`


___

[Go back to \RequestClient\Request2\Cookie](RequestClient_Request2_Cookie)