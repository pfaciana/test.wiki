
# _transition_post_status
___
Hook for managing future post transitions to published.

### Description
___

```php
_transition_post_status ( string $new_status, string $old_status, WP_Post $post )
```

### Parameters
___
#### new_status
> **Required.** *(string)* New post status.
#### old_status
> **Required.** *(string)* Previous post status.
#### post
> **Required.** *(WP_Post)* Post object.

### Globals
___
#### $wpdb
> *(wpdb)* WordPress database abstraction object.


### See Also
___
* wp_clear_scheduled_hook


### Changelog
___

|Version|Description|
|---|---|
|2.3.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)