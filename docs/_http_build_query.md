
# _http_build_query
___
From php.net (modified by Mark Jaquith to behave like the native PHP5 function).

### Description
___

```php
_http_build_query ( array|object $data, string $prefix = NULL, string $sep = NULL, string $key = '', bool $urlencode = TRUE ) : string
```

### Parameters
___
#### data
> **Required.** *(array|object)* An array or object of data. Converted to array.
#### prefix
> **Optional.** *(string)* Numeric index. If set, start parameter numbering with it.  **Default: NULL**
#### sep
> **Optional.** *(string)* Argument separator; defaults to 'arg_separator.output'.  **Default: NULL**
#### key
> **Optional.** *(string)* Used to prefix key name.  **Default: ''**
#### urlencode
> **Optional.** *(bool)* Whether to use urlencode() in the result.  **Default: TRUE**

### Returns
___
*(string)* The query string.

### See Also
___
* [https://secure.php.net/manual/en/function.http-build-query.php](https://secure.php.net/manual/en/function.http-build-query.php)


### Changelog
___

|Version|Description|
|---|---|
|3.2.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)