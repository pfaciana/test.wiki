
# do_enclose
___
Check content for video and audio links to add as enclosures.

### Description
___

```php
do_enclose ( string $content, int $post_ID )
```

Will not add enclosures that have already been added and will remove enclosures that are no longer in the post. This is called as pingbacks and trackbacks.

### Parameters
___
#### content
> **Required.** *(string)* Post Content.
#### post_ID
> **Required.** *(int)* Post ID.

### Globals
___
#### $wpdb
> *(wpdb)* WordPress database abstraction object.


### Changelog
___

|Version|Description|
|---|---|
|1.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)