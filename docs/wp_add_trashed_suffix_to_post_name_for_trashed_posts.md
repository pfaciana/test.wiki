
# wp_add_trashed_suffix_to_post_name_for_trashed_posts
___
Adds a suffix if any trashed posts have a given slug.

### Description
___

```php
wp_add_trashed_suffix_to_post_name_for_trashed_posts ( string $post_name, string $post_ID = 0 )
```

Store its desired (i.e. current) slug so it can try to reclaim it if the post is untrashed.

For internal use.

### Parameters
___
#### post_name
> **Required.** *(string)* Slug.
#### post_ID
> **Optional.** *(string)* Post ID that should be ignored.  **Default: 0**

### Changelog
___

|Version|Description|
|---|---|
|4.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)