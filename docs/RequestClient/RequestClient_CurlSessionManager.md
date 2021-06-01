
# \RequestClient\CurlSessionManager
___



## Synopsis
___

```php
namespace RequestClient;

class CurlSessionManager {

  /* Traits */
  use CurlOptionsTrait, StatusHelpersTrait;

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public __construct ( $urls, $config = [], $init = TRUE ) { }
  public addError ( $message, $pos = NULL ) { }
  public addSessionsToGroup ( $mch, $callback = NULL ) { }
  public close (  ) { }
  public get ( $property, $default = NULL ) { }
  public getErrors ( $pos = NULL ) { }
  public groupFailed ( $message ) { }
  public hasErrors ( $pos = NULL ) { }
  public init (  ) { }
  public isValid (  ) { }
  public processSession ( $ch, $callback = NULL, $errorMessage = NULL ) { }
  public set ( $property, $value = NULL ) { }

}  
```



## Table of Contents
___
### Methods
___
* [__construct](RequestClient_CurlSessionManager~__construct)
* [addError](RequestClient_CurlSessionManager~addError)
* [addSessionsToGroup](RequestClient_CurlSessionManager~addSessionsToGroup)
* [close](RequestClient_CurlSessionManager~close)
* [get](RequestClient_CurlSessionManager~get)
* [getErrors](RequestClient_CurlSessionManager~getErrors)
* [groupFailed](RequestClient_CurlSessionManager~groupFailed)
* [hasErrors](RequestClient_CurlSessionManager~hasErrors)
* [init](RequestClient_CurlSessionManager~init)
* [isValid](RequestClient_CurlSessionManager~isValid)
* [processSession](RequestClient_CurlSessionManager~processSession)
* [set](RequestClient_CurlSessionManager~set)



___

[Go back to Table of Contents](Home)