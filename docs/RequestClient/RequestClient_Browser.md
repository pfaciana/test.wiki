
# \RequestClient\Browser
___



## Synopsis
___

```php
namespace RequestClient;

abstract class Browser {

  /* Traits */
  use UserAgentTrait, QueryTrait, EnvironmentTrait;

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public getCookie ( $key, $path = NULL, $domain = NULL ) { }
  public getCookies (  ) { }
  public getOrigUrl (  ) { }
  public getRequest (  ) { }
  public getRequestHeader ( $key, $join = '; ' ) { }
  public getRequestHeaders ( $join = '; ' ) { }
  public getResponse (  ) { }
  public getResponseHeader ( $key, $join = '; ' ) { }
  public getResponseHeaders ( $join = '; ' ) { }
  public getStatusCode (  ) { }
  public getUrl (  ) { }
  public requestFailed (  ) { }
  public requestSent (  ) { }
  public requestSucceeded (  ) { }

}  
```



## Table of Contents
___
### Methods
___
* [getCookie](RequestClient_Browser~getCookie)
* [getCookies](RequestClient_Browser~getCookies)
* [getOrigUrl](RequestClient_Browser~getOrigUrl)
* [getRequest](RequestClient_Browser~getRequest)
* [getRequestHeader](RequestClient_Browser~getRequestHeader)
* [getRequestHeaders](RequestClient_Browser~getRequestHeaders)
* [getResponse](RequestClient_Browser~getResponse)
* [getResponseHeader](RequestClient_Browser~getResponseHeader)
* [getResponseHeaders](RequestClient_Browser~getResponseHeaders)
* [getStatusCode](RequestClient_Browser~getStatusCode)
* [getUrl](RequestClient_Browser~getUrl)
* [requestFailed](RequestClient_Browser~requestFailed)
* [requestSent](RequestClient_Browser~requestSent)
* [requestSucceeded](RequestClient_Browser~requestSucceeded)



___

[Go back to Table of Contents](Home)