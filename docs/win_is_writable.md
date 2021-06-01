
# win_is_writable
___
Workaround for Windows bug in is_writable() function

### Description
___

```php
win_is_writable ( string $path ) : bool
```

PHP has issues with Windows ACL's for determine if a directory is writable or not, this works around them by checking the ability to open files rather than relying upon PHP to interprate the OS ACL.

### Parameters
___
#### path
> **Required.** *(string)* Windows path to check for write-ability.

### Returns
___
*(bool)* Whether the path is writable.

### See Also
___
* [https://bugs.php.net/bug.php?id=27609](https://bugs.php.net/bug.php?id=27609)
* [https://bugs.php.net/bug.php?id=30931](https://bugs.php.net/bug.php?id=30931)


### Changelog
___

|Version|Description|
|---|---|
|2.8.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)