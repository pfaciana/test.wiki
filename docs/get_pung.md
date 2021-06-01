
# get_pung
___
Retrieve URLs already pinged for a post.

### Description
___

```php
get_pung ( int|WP_Post $post_id ) : bool|string[]
```

### Parameters
___
#### post_id
> **Required.** *(int|WP_Post)* Post ID or object.

### Returns
___
*(bool|string[])* Array of URLs already pinged for the given post, false if the post is not found.

### Changelog
___

|Version|Description|
|---|---|
|4.7.0|`$post_id` can be a WP_Post object.|
|1.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)