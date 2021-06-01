
# \RequestClient\Request2\Cookie::setCookie
___
Manually set all the cookie arguments

### Description
___

```php
public setCookie ( string $name = NULL, string $value = NULL, mixed $expires = 1, string $path = '', string $domain = '', bool $secure = FALSE, bool $httponly = FALSE, string $samesite = NULL, int $maxage = NULL ) : bool
```

The third parameter can also be an associative array of all remaining parameters

### Parameters
___
#### name
> **Required.** *(string)* Name
#### value
> **Required.** *(string)* Value
#### expires
> **Optional.** *(mixed)* Expires  **Default: 1**
#### path
> **Optional.** *(string)* Path  **Default: ''**
#### domain
> **Optional.** *(string)* Domain  **Default: ''**
#### secure
> **Optional.** *(bool)* Secure  **Default: FALSE**
#### httponly
> **Optional.** *(bool)* HttpOnly  **Default: FALSE**
#### samesite
> **Required.** *(string)* SameSite
#### maxage
> **Required.** *(int)* Max-Age

### Returns
___
*(bool)* `TRUE` on success and `FALSE` on failure


___

[Go back to \RequestClient\Request2\Cookie](RequestClient_Request2_Cookie)