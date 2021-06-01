
# is_sticky
___
Determines whether a post is sticky.

### Description
___

```php
is_sticky ( int $post_id = 0 ) : bool
```

Sticky posts should remain at the top of The Loop. If the post ID is not given, then The Loop ID for the current post will be used.

For more information on this and similar theme functions, check out the {@link https://developer.wordpress.org/themes/basics/conditional-tags Conditional Tags} article in the Theme Developer Handbook.

### Parameters
___
#### post_id
> **Optional.** *(int)* Post ID.  **Default: 'ID of the global $post'**

### Returns
___
*(bool)* Whether post is sticky.

### Changelog
___

|Version|Description|
|---|---|
|2.7.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)