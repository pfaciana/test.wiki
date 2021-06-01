
# get_posts_by_author_sql
___
Retrieve the post SQL based on capability, author, and type.

### Description
___

```php
get_posts_by_author_sql ( string|string[] $post_type, bool $full = TRUE, int $post_author = NULL, bool $public_only = FALSE ) : string
```

### Parameters
___
#### post_type
> **Required.** *(string|string[])* Single post type or an array of post types.
#### full
> **Optional.** *(bool)* Returns a full WHERE statement instead of just an 'andalso' term.  **Default: TRUE**
#### post_author
> **Optional.** *(int)* Query posts having a single author ID.  **Default: NULL**
#### public_only
> **Optional.** *(bool)* Only return public posts. Skips cap checks for $current_user.  **Default: FALSE**

### Returns
___
*(string)* SQL WHERE code that can be added to a query.

### Globals
___
#### $wpdb
> *(wpdb)* WordPress database abstraction object.


### See Also
___
* [get_private_posts_cap_sql](get_private_posts_cap_sql)


### Changelog
___

|Version|Description|
|---|---|
|4.3.0|Introduced the ability to pass an array of post types to `$post_type`.|
|3.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)