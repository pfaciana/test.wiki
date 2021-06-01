
# \RequestClient\Request2\Cookie::getFullCookie
___
Get the full cookie with all it's parameters

### Description
___

```php
public Cookie,getFullCookie ( $join = '; ', $keys = ['a', 1, TRUE, NULL,], string $undefined = NULL, array $undefined = NULL ) : string
```

### Parameters
___
#### join
> **Optional.**   **Default: ';'**
#### keys
> **Optional.**   **Default: ['a', 1, TRUE, NULL,]**
#### undefined
> **Required.** *(string)* The delimiter to join the params
#### undefined
> **Required.** *(array)* Keys to filter in the response

### Returns
___
*(string)* Url encoded string