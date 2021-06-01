
# get_to_ping
___
Retrieve URLs that need to be pinged.

### Description
___

```php
get_to_ping ( int|WP_Post $post_id ) : string[]|false
```

### Parameters
___
#### post_id
> **Required.** *(int|WP_Post)* Post Object or ID

### Returns
___
*(string[]|false)* List of URLs yet to ping.

### Changelog
___

|Version|Description|
|---|---|
|4.7.0|`$post_id` can be a WP_Post object.|
|1.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)