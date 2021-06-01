
# wp_after_insert_post
___
Fires actions after a post, its terms and meta data has been saved.

### Description
___

```php
wp_after_insert_post ( int|WP_Post $post, bool $update, null|WP_Post $post_before )
```

### Parameters
___
#### post
> **Required.** *(int|WP_Post)* The post ID or object that has been saved.
#### update
> **Required.** *(bool)* Whether this is an existing post being updated.
#### post_before
> **Required.** *(null|WP_Post)* Null for new posts, the WP_Post object prior to the update for updated posts.

### Changelog
___

|Version|Description|
|---|---|
|5.6.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)