
# get_private_posts_cap_sql
___
Retrieve the private post SQL based on capability.

### Description
___

```php
get_private_posts_cap_sql ( string|array $post_type ) : string
```

This function provides a standardized way to appropriately select on the post_status of a post type. The function will return a piece of SQL code that can be added to a WHERE clause; this SQL is constructed to allow all published posts, and all private posts to which the user has access.

### Parameters
___
#### post_type
> **Required.** *(string|array)* Single post type or an array of post types. Currently only supports 'post' or 'page'.

### Returns
___
*(string)* SQL code that can be added to a where clause.

### Changelog
___

|Version|Description|
|---|---|
|4.3.0|Added the ability to pass an array to `$post_type`.|
|2.2.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)