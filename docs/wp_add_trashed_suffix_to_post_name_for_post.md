
# wp_add_trashed_suffix_to_post_name_for_post
___
Adds a trashed suffix for a given post.

### Description
___

```php
wp_add_trashed_suffix_to_post_name_for_post ( WP_Post $post ) : string
```

Store its desired (i.e. current) slug so it can try to reclaim it if the post is untrashed.

For internal use.

### Parameters
___
#### post
> **Required.** *(WP_Post)* The post.

### Returns
___
*(string)* New slug for the post.

### Changelog
___

|Version|Description|
|---|---|
|4.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)