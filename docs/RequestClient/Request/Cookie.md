
# Cookie
___
Class Cookie


## Synopsis
___

```php
class Cookie {

  /* Constants */
  None.

  /* Properties */
  public object $data ;
  public float $frameRate ;
  public string $iuserinfo ;
  public \DateTime $sharedDateTime ;
  public DateTimeZone[] $timezones ;
  public string $uri ;

  /* Methods */
  public __construct ( string|array $cookie = NULL, string $url = NULL, int $timestamp = NULL )
  public creditCardNumber ( $type = NULL, $formatted = FALSE, $separator = '-' ) : string
  public dateTimeBetween ( $startDate = '-30 years', $endDate = 'now', $timezone = NULL ) : \DateTime
  public getCookie (  ) : mixed
  public getFullCookie ( string $join = '; ', array $keys = [] ) : string
  public getKey (  ) : mixed
  public getParam ( string $key, bool $raw = FALSE ) : mixed
  public getValue (  ) : mixed
  public isExpired (  ) : bool
  public randomElements ( array $array = ['a', 'b', 'c',], $count = 1, $allowDuplicates = FALSE ) : array
  public randomKey ( array $array = [] ) : int|string|null
  public setCookie ( string $name = NULL, string $value = NULL, mixed $expires = 0, string $path = '', string $domain = '', bool $secure = FALSE, bool $httponly = FALSE, string $samesite = NULL, int $maxage = NULL ) : bool
  public setKey ( string $key ) : mixed
  public setParam ( string $key, mixed $value = TRUE ) : mixed
  public setValue ( mixed $value ) : mixed
  public word (  ) : string

}  
```



## Table of Contents
___
### Properties
___
* [data](RequestClient_Request_Cookie~data.md)
* [frameRate](RequestClient_Request_Cookie~frameRate.md)
* [iuserinfo](RequestClient_Request_Cookie~iuserinfo.md)
* [sharedDateTime](RequestClient_Request_Cookie~sharedDateTime.md)
* [timezones](RequestClient_Request_Cookie~timezones.md)
* [uri](RequestClient_Request_Cookie~uri.md)

### Methods
___
* [__construct](RequestClient_Request_Cookie~__construct.md) - Cookie constructor.
* [creditCardNumber](RequestClient_Request_Cookie~creditCardNumber.md)
* [dateTimeBetween](RequestClient_Request_Cookie~dateTimeBetween.md)
* [getCookie](RequestClient_Request_Cookie~getCookie.md) - Get a url encoded key/value pair for the cookie
* [getFullCookie](RequestClient_Request_Cookie~getFullCookie.md) - Get the full cookie with all it's parameters
* [getKey](RequestClient_Request_Cookie~getKey.md) - Get the key for the cookie
* [getParam](RequestClient_Request_Cookie~getParam.md) - Get a cookie details by key
* [getValue](RequestClient_Request_Cookie~getValue.md) - Get value for this cookie
* [isExpired](RequestClient_Request_Cookie~isExpired.md) - Determines if the cookie is expired or not
* [randomElements](RequestClient_Request_Cookie~randomElements.md) - )
* [randomKey](RequestClient_Request_Cookie~randomKey.md) - Create a random key.
* [setCookie](RequestClient_Request_Cookie~setCookie.md) - Manually set all the cookie arguments
* [setKey](RequestClient_Request_Cookie~setKey.md) - Set the key for the cookie
* [setParam](RequestClient_Request_Cookie~setParam.md) - Manually define a key
* [setValue](RequestClient_Request_Cookie~setValue.md) - Set the value for the cookie. No normalizing is done at this stage.
* [word](RequestClient_Request_Cookie~word.md)


### Options
___

|Tag|Summary|
|---|---|
|@package|RequestClient\Request|
