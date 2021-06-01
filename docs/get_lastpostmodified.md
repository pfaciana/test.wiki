
# get_lastpostmodified
___
Get the most recent time that a post on the site was modified.

### Description
___

```php
get_lastpostmodified ( string $timezone = 'server', string $post_type = 'any' ) : string
```

The server timezone is the default and is the difference between GMT and server time. The 'blog' value is just when the last post was modified. The 'gmt' is when the last post was modified in GMT time.

### Parameters
___
#### timezone
> **Optional.** *(string)* The timezone for the timestamp. See get_lastpostdate() for information on accepted values.  **Default: 'server'**
#### post_type
> **Optional.** *(string)* The post type to check.  **Default: 'any'**

### Returns
___
*(string)* The timestamp in 'Y-m-d H:i:s' format, or false on failure.

### Changelog
___

|Version|Description|
|---|---|
|4.4.0|The `$post_type` argument was added.|
|1.2.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)