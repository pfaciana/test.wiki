
# _deprecated_constructor
___
Marks a constructor as deprecated and informs when it has been used.

### Description
___

```php
_deprecated_constructor ( string $class, string $version, string $parent_class = '' )
```

Similar to _deprecated_function(), but with different strings. Used to remove PHP4 style constructors.

The current behavior is to trigger a user error if `WP_DEBUG` is true.

This function is to be used in every PHP4 style constructor method that is deprecated.

### Parameters
___
#### class
> **Required.** *(string)* The class containing the deprecated constructor.
#### version
> **Required.** *(string)* The version of WordPress that deprecated the function.
#### parent_class
> **Optional.** *(string)* The parent class calling the deprecated constructor.  **Default: ''**

### Changelog
___

|Version|Description|
|---|---|
|4.5.0|Added the `$parent_class` parameter.|
|4.3.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)