
# \RequestClient\Request2\Cookie::setCookie
___
Manually set all the cookie arguments

### Description
___

```php
public Cookie,setCookie ( string $name = NULL, $value = NULL, $expires = 1, $path = '', $domain = '', $secure = FALSE, $httponly = FALSE, $samesite = NULL, $maxage = NULL, string $undefined = NULL, string $undefined = NULL, mixed $undefined = NULL, string $undefined = NULL, string $undefined = NULL, bool $undefined = NULL, bool $undefined = NULL, string $undefined = NULL, int $undefined = NULL ) : bool
```

The third parameter can also be an associative array of all remaining parameters

### Parameters
___
#### name
> **Required.** *(string)*
#### value
> **Required.**
#### expires
> **Optional.**   **Default: 1**
#### path
> **Optional.**   **Default: ''**
#### domain
> **Optional.**   **Default: ''**
#### secure
> **Optional.**   **Default: FALSE**
#### httponly
> **Optional.**   **Default: FALSE**
#### samesite
> **Required.**
#### maxage
> **Required.**
#### undefined
> **Required.** *(string)* Name
#### undefined
> **Required.** *(string)* Value
#### undefined
> **Required.** *(mixed)* Expires
#### undefined
> **Required.** *(string)* Path
#### undefined
> **Required.** *(string)* Domain
#### undefined
> **Required.** *(bool)* Secure
#### undefined
> **Required.** *(bool)* HttpOnly
#### undefined
> **Required.** *(string)* SameSite
#### undefined
> **Required.** *(int)* Max-Age

### Returns
___
*(bool)* `TRUE` on success and `FALSE` on failure