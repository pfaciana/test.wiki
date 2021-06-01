
# wp_check_post_hierarchy_for_loops
___
Check the given subset of the post hierarchy for hierarchy loops.

### Description
___

```php
wp_check_post_hierarchy_for_loops ( int $post_parent, int $post_ID ) : int
```

Prevents loops from forming and breaks those that it finds. Attached to the {@see 'wp_insert_post_parent'} filter.

### Parameters
___
#### post_parent
> **Required.** *(int)* ID of the parent for the post we're checking.
#### post_ID
> **Required.** *(int)* ID of the post we're checking.

### Returns
___
*(int)* The new post_parent for the post, 0 otherwise.

### See Also
___
* wp_find_hierarchy_loop


### Changelog
___

|Version|Description|
|---|---|
|3.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)