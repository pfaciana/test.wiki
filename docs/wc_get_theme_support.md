
# wc_get_theme_support
___
Return "theme support" values from the current theme, if set.

### Description
___

```php
wc_get_theme_support ( string $prop = '', mixed $default = NULL ) : mixed
```

### Parameters
___
#### prop
> **Optional.** *(string)* Name of prop (or key::subkey for arrays of props) if you want a specific value. Leave blank to get all props as an array.  **Default: ''**
#### default
> **Required.** *(mixed)* Optional value to return if the theme does not declare support for a prop.

### Returns
___
*(mixed)* Value of prop(s).

### Changelog
___

|Version|Description|
|---|---|
|3.3.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)