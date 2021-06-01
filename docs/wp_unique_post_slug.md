
# wp_unique_post_slug
___
Computes a unique slug for the post, when given the desired slug and some post details.

### Description
___

```php
wp_unique_post_slug ( string $slug, int $post_ID, string $post_status, string $post_type, int $post_parent ) : string
```

### Parameters
___
#### slug
> **Required.** *(string)* The desired slug (post_name).
#### post_ID
> **Required.** *(int)* Post ID.
#### post_status
> **Required.** *(string)* No uniqueness checks are made if the post is still draft or pending.
#### post_type
> **Required.** *(string)* Post type.
#### post_parent
> **Required.** *(int)* Post parent ID.

### Returns
___
*(string)* Unique slug for the post, based on $post_name (with a -1, -2, etc. suffix)

### Globals
___
#### $wpdb
> *(wpdb)* WordPress database abstraction object.
#### $wp_rewrite
> *(WP_Rewrite)* WordPress rewrite component.


### Changelog
___

|Version|Description|
|---|---|
|2.8.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)