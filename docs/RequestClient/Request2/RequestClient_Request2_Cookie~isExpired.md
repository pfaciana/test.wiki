
# \RequestClient\Request2\Cookie::isExpired
___
Determines if the cookie is expired or not

### Description
___

```php
public isExpired (  ) : bool
```

A cookie is NOT expired if there is no `Expires`, `Max-Age` data provided `Expires` is in the past `Max-Age` is <= 0 !!note: `Max-Age` overrides `Expires`

### Returns
___
*(bool)* Is the cookie expired


___

[Go back to \RequestClient\Request2\Cookie](RequestClient_Request2_Cookie)