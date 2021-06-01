
# wp_normalize_path
___
Normalize a filesystem path.

### Description
___

```php
wp_normalize_path ( string $path ) : string
```

On windows systems, replaces backslashes with forward slashes and forces upper-case drive letters. Allows for two leading slashes for Windows network shares, but ensures that all other duplicate slashes are reduced to a single.

### Parameters
___
#### path
> **Required.** *(string)* Path to normalize.

### Returns
___
*(string)* Normalized path.

### Changelog
___

|Version|Description|
|---|---|
|4.9.7|Allows for PHP file wrappers.|
|4.5.0|Allows for Windows network shares.|
|4.4.0|Ensures upper-case drive letters on Windows systems.|
|3.9.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)