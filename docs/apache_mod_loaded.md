
# apache_mod_loaded
___
Does the specified module exist in the Apache config?

### Description
___

```php
apache_mod_loaded ( string $mod, bool $default = FALSE ) : bool
```

### Parameters
___
#### mod
> **Required.** *(string)* The module, e.g. mod_rewrite.
#### default
> **Optional.** *(bool)* The default return value if the module is not found.  **Default: FALSE**

### Returns
___
*(bool)* Whether the specified module is loaded.

### Globals
___
#### $is_apache
> *(bool)*


### Changelog
___

|Version|Description|
|---|---|
|2.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)