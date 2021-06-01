
# build_query
___
Build URL query based on an associative and, or indexed array.

### Description
___

```php
build_query ( array $data ) : string
```

This is a convenient function for easily building url queries. It sets the separator to '&' and uses _http_build_query() function.

### Parameters
___
#### data
> **Required.** *(array)* URL-encode key/value pairs.

### Returns
___
*(string)* URL-encoded string.

### See Also
___
* [_http_build_query](_http_build_query) - Used to build the query
* [for more on what http_build_query() does.](https://secure.php.net/manual/en/function.http-build-query.php)


### Changelog
___

|Version|Description|
|---|---|
|2.3.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)