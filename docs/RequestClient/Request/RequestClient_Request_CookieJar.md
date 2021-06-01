
# \RequestClient\Request\CookieJar
___



## Synopsis
___

```php
namespace RequestClient\Request;

class CookieJar {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public __construct ( $cookies = [], $url = NULL ) { }
  public clear (  ) { }
  public expire ( $name, $path = NULL, $domain = NULL ) { }
  public flushExpiredCookies (  ) { }
  public get ( $key, $path = NULL, $domain = NULL ) { }
  public getAll ( $uri = NULL, $join = FALSE ) { }
  public getHeaderCookie ( $join = '; ', $uri = NULL, $includePrefix = FALSE ) { }
  public set ( $cookies, $url = NULL ) { }

}  
```



## Table of Contents
___
### Methods
___
* [__construct](RequestClient_Request_CookieJar~__construct)
* [clear](RequestClient_Request_CookieJar~clear)
* [expire](RequestClient_Request_CookieJar~expire)
* [flushExpiredCookies](RequestClient_Request_CookieJar~flushExpiredCookies)
* [get](RequestClient_Request_CookieJar~get)
* [getAll](RequestClient_Request_CookieJar~getAll)
* [getHeaderCookie](RequestClient_Request_CookieJar~getHeaderCookie)
* [set](RequestClient_Request_CookieJar~set)



___

[Go back to Table of Contents](Home)