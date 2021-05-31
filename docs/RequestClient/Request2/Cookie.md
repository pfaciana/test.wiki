
# Cookie
___
Class Cookie


## Synopsis
___

```php
abstract class Cookie extends CookieHeaders {

  /* Traits */
  use CurlProxyTrait, CurlProxyTrait2 {

  }

  /* Constants */
  public array CONSTANT4 = 'constant value 4';
  public array CONSTANT5 = 'constant value 5';
  public CONSTANT6 = 'constant value 6';
  public CONSTANT7 = 'constant value 7';
  public CONSTANT8 = 'constant value 8';

  /* Properties */
  None.

  /* Methods */
  public __construct ( string|array $cookie = NULL, string $url = NULL, int $timestamp = NULL )
  public getCookie (  ) : mixed
  public getFullCookie ( string $join = '; ', array $keys = ['a', 1, TRUE, NULL,] ) : string
  public getKey (  ) : mixed
  public getParam ( string $key, bool $raw = FALSE ) : mixed
  public getValue (  ) : mixed
  public isExpired (  ) : bool
  public setCookie ( string $name = NULL, string $value = NULL, mixed $expires = 1, string $path = '', string $domain = '', bool $secure = FALSE, bool $httponly = FALSE, string $samesite = NULL, int $maxage = NULL ) : bool
  public setKey ( string $key ) : mixed
  public setParam ( string $key, mixed $value = TRUE ) : mixed
  public setValue ( mixed $value ) : void

}  
```



## Table of Contents
___
### Constants
___
* [CONSTANT4](RequestClient_Request2_Cookie~CONSTANT4.md)
* [CONSTANT5](RequestClient_Request2_Cookie~CONSTANT5.md) - summary
* [CONSTANT6](RequestClient_Request2_Cookie~CONSTANT6.md) -  Multi-line 2 *
* [CONSTANT7](RequestClient_Request2_Cookie~CONSTANT7.md) -  Multi-line 1 *
* [CONSTANT8](RequestClient_Request2_Cookie~CONSTANT8.md) - // Inline

### Methods
___
* [__construct](RequestClient_Request2_Cookie~__construct.md) - Cookie constructor.
* [getCookie](RequestClient_Request2_Cookie~getCookie.md) - Get a url encoded key/value pair for the cookie
* [getFullCookie](RequestClient_Request2_Cookie~getFullCookie.md) - Get the full cookie with all it's parameters
* [getKey](RequestClient_Request2_Cookie~getKey.md) - Get the key for the cookie
* [getParam](RequestClient_Request2_Cookie~getParam.md) - Get a cookie details by key
* [getValue](RequestClient_Request2_Cookie~getValue.md) - Get value for this cookie
* [isExpired](RequestClient_Request2_Cookie~isExpired.md) - Determines if the cookie is expired or not
* [setCookie](RequestClient_Request2_Cookie~setCookie.md) - Manually set all the cookie arguments
* [setKey](RequestClient_Request2_Cookie~setKey.md) - Set the key for the cookie
* [setParam](RequestClient_Request2_Cookie~setParam.md) - Manually define a key
* [setValue](RequestClient_Request2_Cookie~setValue.md) - Set the value for the cookie. No normalizing is done at this stage.


### Options
___

|Tag|Summary|
|---|---|
|@package|RequestClient\Request|
