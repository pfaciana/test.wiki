
# _deprecated_function
___
Mark a function as deprecated and inform when it has been used.

### Description
___

```php
_deprecated_function ( string $function, string $version, string $replacement = NULL )
```

There is a {@see 'hook deprecated_function_run'} that will be called that can be used to get the backtrace up to what file and function called the deprecated function.

The current behavior is to trigger a user error if `WP_DEBUG` is true.

This function is to be used in every function that is deprecated.

### Parameters
___
#### function
> **Required.** *(string)* The function that was called.
#### version
> **Required.** *(string)* The version of WordPress that deprecated the function.
#### replacement
> **Optional.** *(string)* The function that should have been called.  **Default: NULL**

### Changelog
___

|Version|Description|
|---|---|
|2.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)