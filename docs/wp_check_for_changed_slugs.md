
# wp_check_for_changed_slugs
___
Check for changed slugs for published post objects and save the old slug.

### Description
___

```php
wp_check_for_changed_slugs ( int $post_id, WP_Post $post, WP_Post $post_before )
```

The function is used when a post object of any type is updated, by comparing the current and previous post objects.

If the slug was changed and not already part of the old slugs then it will be added to the post meta field ('_wp_old_slug') for storing old slugs for that post.

The most logically usage of this function is redirecting changed post objects, so that those that linked to an changed post will be redirected to the new post.

### Parameters
___
#### post_id
> **Required.** *(int)* Post ID.
#### post
> **Required.** *(WP_Post)* The Post Object
#### post_before
> **Required.** *(WP_Post)* The Previous Post Object

### Changelog
___

|Version|Description|
|---|---|
|2.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)