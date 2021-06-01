
# add_ping
___
Add a URL to those already pinged.

### Description
___

```php
add_ping ( int|WP_Post $post_id, string|array $uri ) : int|false
```

### Parameters
___
#### post_id
> **Required.** *(int|WP_Post)* Post object or ID.
#### uri
> **Required.** *(string|array)* Ping URI or array of URIs.

### Returns
___
*(int|false)* How many rows were updated.

### Globals
___
#### $wpdb
> *(wpdb)* WordPress database abstraction object.


### Changelog
___

|Version|Description|
|---|---|
|4.7.0|`$uri` can be an array of URIs.|
|1.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)