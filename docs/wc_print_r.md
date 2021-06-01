
# wc_print_r
___
Prints human-readable information about a variable.

### Description
___

```php
wc_print_r ( mixed $expression, bool $return = FALSE ) : string|bool
```

Some server environments blacklist some debugging functions. This function provides a safe way to turn an expression into a printable, readable form without calling blacklisted functions.

### Parameters
___
#### expression
> **Required.** *(mixed)* The expression to be printed.
#### return
> **Optional.** *(bool)* Set to true to return the human-readable string.  **Default: FALSE**

### Returns
___
*(string|bool)* False if expression could not be printed. True if the expression was printed. If $return is true, a string representation will be returned.

### Changelog
___

|Version|Description|
|---|---|
|3.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)