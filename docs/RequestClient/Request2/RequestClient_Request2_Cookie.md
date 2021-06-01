
# \RequestClient\Request2\Cookie
___
Class Cookie


## Synopsis
___

```php
namespace RequestClient\Request2;

abstract class Cookie extends CookieHeaders {

  /* Traits */
  use CurlProxyTrait, CurlProxyTrait2;

  /* Public Constants */
  public array CONSTANT4 = 'constant value 4';
  public array CONSTANT5 = 'constant value 5';
  public CONSTANT6 = 'constant value 6';
  public CONSTANT7 = 'constant value 7';
  public CONSTANT8 = 'constant value 8';

  /* No Public Properties */

  /* Public Methods */
  public __construct ( string|array $cookie = NULL, string $url = NULL, int $timestamp = NULL ) { }
  public getCookie (  ) : mixed { }
  public getFullCookie ( string $join = '; ', array $keys = ['a', 1, TRUE, NULL,] ) : string { }
  public getKey (  ) : mixed { }
  public getParam ( string $key, bool $raw = FALSE ) : mixed { }
  public getValue (  ) : mixed { }
  public isExpired (  ) : bool { }
  public setCookie ( string $name = NULL, string $value = NULL, mixed $expires = 1, string $path = '', string $domain = '', bool $secure = FALSE, bool $httponly = FALSE, string $samesite = NULL, int $maxage = NULL ) : bool { }
  public setKey ( string $key ) : mixed { }
  public setParam ( string $key, mixed $value = TRUE ) : mixed { }
  public setValue ( mixed $value ) : void { }

}  
```



## Table of Contents
___
### Constants
___
* [CONSTANT4](RequestClient_Request2_Cookie~CONSTANT4)
* [CONSTANT5](RequestClient_Request2_Cookie~CONSTANT5) - summary
* [CONSTANT6](RequestClient_Request2_Cookie~CONSTANT6) -  Multi-line 2 *
* [CONSTANT7](RequestClient_Request2_Cookie~CONSTANT7) -  Multi-line 1 *
* [CONSTANT8](RequestClient_Request2_Cookie~CONSTANT8) - // Inline

### Methods
___
* [__construct](RequestClient_Request2_Cookie~__construct) - Cookie constructor.
* [getCookie](RequestClient_Request2_Cookie~getCookie) - Get a url encoded key/value pair for the cookie
* [getFullCookie](RequestClient_Request2_Cookie~getFullCookie) - Get the full cookie with all it's parameters
* [getKey](RequestClient_Request2_Cookie~getKey) - Get the key for the cookie
* [getParam](RequestClient_Request2_Cookie~getParam) - Get a cookie details by key
* [getValue](RequestClient_Request2_Cookie~getValue) - Get value for this cookie
* [isExpired](RequestClient_Request2_Cookie~isExpired) - Determines if the cookie is expired or not
* [setCookie](RequestClient_Request2_Cookie~setCookie) - Manually set all the cookie arguments
* [setKey](RequestClient_Request2_Cookie~setKey) - Set the key for the cookie
* [setParam](RequestClient_Request2_Cookie~setParam) - Manually define a key
* [setValue](RequestClient_Request2_Cookie~setValue) - Set the value for the cookie. No normalizing is done at this stage.


### Options
___

|Tag|Summary|
|---|---|
|@package|RequestClient\Request|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)