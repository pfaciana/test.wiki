
# check_and_publish_future_post
___
Publish future post and make sure post ID has future post status.

### Description
___

```php
check_and_publish_future_post ( int|WP_Post $post_id )
```

Invoked by cron 'publish_future_post' event. This safeguard prevents cron from publishing drafts, etc.

### Parameters
___
#### post_id
> **Required.** *(int|WP_Post)* Post ID or post object.

### Changelog
___

|Version|Description|
|---|---|
|2.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)