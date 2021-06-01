
# \RequestClient\Request\Cookie
___
Class Cookie


## Synopsis
___

```php
namespace RequestClient\Request;

class Cookie {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public __construct ( string|array $cookie = NULL, string $url = NULL, int $timestamp = NULL ) { }
  public getCookie (  ) : mixed { }
  public getFullCookie ( string $join = '; ', array $keys = [] ) : string { }
  public getKey (  ) : mixed { }
  public getParam ( string $key, bool $raw = FALSE ) : mixed { }
  public getValue (  ) : mixed { }
  public isExpired (  ) : bool { }
  public setCookie ( string $name = NULL, string $value = NULL, mixed $expires = 0, string $path = '', string $domain = '', bool $secure = FALSE, bool $httponly = FALSE, string $samesite = NULL, int $maxage = NULL ) : bool { }
  public setKey ( string $key ) : mixed { }
  public setParam ( string $key, mixed $value = TRUE ) : mixed { }
  public setValue ( mixed $value ) : mixed { }

}  
```



## Table of Contents
___
### Methods
___
* [__construct](RequestClient_Request_Cookie~__construct) - Cookie constructor.
* [getCookie](RequestClient_Request_Cookie~getCookie) - Get a url encoded key/value pair for the cookie
* [getFullCookie](RequestClient_Request_Cookie~getFullCookie) - Get the full cookie with all it's parameters
* [getKey](RequestClient_Request_Cookie~getKey) - Get the key for the cookie
* [getParam](RequestClient_Request_Cookie~getParam) - Get a cookie details by key
* [getValue](RequestClient_Request_Cookie~getValue) - Get value for this cookie
* [isExpired](RequestClient_Request_Cookie~isExpired) - Determines if the cookie is expired or not
* [setCookie](RequestClient_Request_Cookie~setCookie) - Manually set all the cookie arguments
* [setKey](RequestClient_Request_Cookie~setKey) - Set the key for the cookie
* [setParam](RequestClient_Request_Cookie~setParam) - Manually define a key
* [setValue](RequestClient_Request_Cookie~setValue) - Set the value for the cookie. No normalizing is done at this stage.


### Options
___

|Tag|Summary|
|---|---|
|@package|RequestClient\Request|



___

[Go back to Table of Contents](Home)