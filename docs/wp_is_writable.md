
# wp_is_writable
___
Determine if a directory is writable.

### Description
___

```php
wp_is_writable ( string $path ) : bool
```

This function is used to work around certain ACL issues in PHP primarily affecting Windows Servers.

### Parameters
___
#### path
> **Required.** *(string)* Path to check for write-ability.

### Returns
___
*(bool)* Whether the path is writable.

### See Also
___
* [win_is_writable](win_is_writable)


### Changelog
___

|Version|Description|
|---|---|
|3.6.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)