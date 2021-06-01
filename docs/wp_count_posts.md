
# wp_count_posts
___
Count number of posts of a post type and if user has permissions to view.

### Description
___

```php
wp_count_posts ( string $type = 'post', string $perm = '' ) : object
```

This function provides an efficient method of finding the amount of post's type a blog has. Another method is to count the amount of items in get_posts(), but that method has a lot of overhead with doing so. Therefore, when developing for 2.5+, use this function instead.

The $perm parameter checks for 'readable' value and if the user can read private posts, it will display that for the user that is signed in.

### Parameters
___
#### type
> **Optional.** *(string)* Post type to retrieve count.  **Default: 'post'**
#### perm
> **Optional.** *(string)* 'readable' or empty.  **Default: ''**

### Returns
___
*(object)* Number of posts for each status.

### Globals
___
#### $wpdb
> *(wpdb)* WordPress database abstraction object.


### Changelog
___

|Version|Description|
|---|---|
|2.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)