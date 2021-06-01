
# _get_last_post_time
___
Gets the timestamp of the last time any post was modified or published.

### Description
___

```php
_get_last_post_time ( string $timezone, string $field, string $post_type = 'any' ) : string|false
```

### Parameters
___
#### timezone
> **Required.** *(string)* The timezone for the timestamp. See get_lastpostdate(). for information on accepted values.
#### field
> **Required.** *(string)* Post field to check. Accepts 'date' or 'modified'.
#### post_type
> **Optional.** *(string)* The post type to check.  **Default: 'any'**

### Returns
___
*(string|false)* The timestamp in 'Y-m-d H:i:s' format, or false on failure.

### Globals
___
#### $wpdb
> *(wpdb)* WordPress database abstraction object.


### Changelog
___

|Version|Description|
|---|---|
|4.4.0|The `$post_type` argument was added.|
|3.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)