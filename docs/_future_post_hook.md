
# _future_post_hook
___
Hook used to schedule publication for a post marked for the future.

### Description
___

```php
_future_post_hook ( int $deprecated, WP_Post $post )
```

The $post properties used and must exist are 'ID' and 'post_date_gmt'.

### Parameters
___
#### deprecated
> **Required.** *(int)* Not used. Can be set to null. Never implemented. Not marked as deprecated with _deprecated_argument() as it conflicts with wp_transition_post_status() and the default filter for _future_post_hook().
#### post
> **Required.** *(WP_Post)* Post object.

### Changelog
___

|Version|Description|
|---|---|
|2.3.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)