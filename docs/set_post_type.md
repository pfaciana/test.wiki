
# set_post_type
___
Update the post type for the post ID.

### Description
___

```php
set_post_type ( int $post_id = 0, string $post_type = 'post' ) : int|false
```

The page or post cache will be cleaned for the post ID.

### Parameters
___
#### post_id
> **Optional.** *(int)* Post ID to change post type.  **Default: 0**
#### post_type
> **Optional.** *(string)* Post type. Accepts 'post' or 'page' to name a few.  **Default: 'post'**

### Returns
___
*(int|false)* Amount of rows changed. Should be 1 for success and 0 for failure.

### Globals
___
#### $wpdb
> *(wpdb)* WordPress database abstraction object.


### Changelog
___

|Version|Description|
|---|---|
|2.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)