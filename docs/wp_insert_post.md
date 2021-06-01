
# wp_insert_post
___
Insert or update a post.

### Description
___

```php
wp_insert_post ( array $postarr, bool $wp_error = FALSE, bool $fire_after_hooks = TRUE ) : int|WP_Error
```

If the $postarr parameter has 'ID' set to a value, then post will be updated.

You can set the post date manually, by setting the values for 'post_date' and 'post_date_gmt' keys. You can close the comments or open the comments by setting the value for 'comment_status' key.

### Parameters
___
#### postarr
> **Required.** *(array)* An array of elements that make up a post to update or insert.  **Default: ['ID' => 0, 'post_author' => 'the current user ID', 'post_date' => 'the current time', 'post_date_gmt' => 'the value of `$post_date`', 'post_content' => 'empty', 'post_content_filtered' => 'empty', 'post_title' => 'empty', 'post_excerpt' => 'empty', 'post_status' => 'draft', 'post_type' => 'post', 'comment_status' => 'the value of "default_comment_status" option', 'ping_status' => 'the value of "default_ping_status" option', 'post_password' => 'empty', 'post_name' => 'the sanitized post title\ when creating a new post', 'to_ping' => 'empty', 'pinged' => 'empty', 'post_modified' => 'the current time', 'post_modified_gmt' => 'the current time', 'post_parent' => 0, 'menu_order' => 0, 'post_mime_type' => 'empty', 'guid' => 'empty', 'post_category' => 'value of the "default_category" option', 'tags_input' => 'empty', 'tax_input' => 'empty', 'meta_input' => 'empty',]**
> 
> |Name|Type|Description|
> |---|---|---|
> |**ID**|*(int)*|The post ID. If equal to something other than 0, the post with that ID will be updated. **Default: 0**|
> |**post_author**|*(int)*|The ID of the user who added the post. **Default: 'the current user ID'**|
> |**post_date**|*(string)*|The date of the post. **Default: 'the current time'**|
> |**post_date_gmt**|*(string)*|The date of the post in the GMT timezone. **Default: 'the value of `$post_date`'**|
> |**post_content**|*(mixed)*|The post content. **Default: 'empty'**|
> |**post_content_filtered**|*(string)*|The filtered post content. **Default: ''**|
> |**post_title**|*(string)*|The post title. **Default: ''**|
> |**post_excerpt**|*(string)*|The post excerpt. **Default: ''**|
> |**post_status**|*(string)*|The post status. **Default: 'draft'**|
> |**post_type**|*(string)*|The post type. **Default: 'post'**|
> |**comment_status**|*(string)*|Whether the post can accept comments. Accepts 'open' or 'closed'. **Default: 'the value of "default_comment_status" option'**|
> |**ping_status**|*(string)*|Whether the post can accept pings. Accepts 'open' or 'closed'. **Default: 'the value of "default_ping_status" option'**|
> |**post_password**|*(string)*|The password to access the post. **Default: ''**|
> |**post_name**|*(string)*|The post name. **Default: 'the sanitized post title when creating a new post'**|
> |**to_ping**|*(string)*|Space or carriage return-separated list of URLs to ping. **Default: ''**|
> |**pinged**|*(string)*|Space or carriage return-separated list of URLs that have been pinged. **Default: ''**|
> |**post_modified**|*(string)*|The date when the post was last modified. **Default: 'the current time'**|
> |**post_modified_gmt**|*(string)*|The date when the post was last modified in the GMT timezone. **Default: 'the current time'**|
> |**post_parent**|*(int)*|Set this for the post it belongs to, if any. **Default: 0**|
> |**menu_order**|*(int)*|The order the post should be displayed in. **Default: 0**|
> |**post_mime_type**|*(string)*|The mime type of the post. **Default: ''**|
> |**guid**|*(string)*|Global Unique ID for referencing the post. **Default: ''**|
> |**post_category**|*(array)*|Array of category IDs. **Default: 'value of the "default_category" option'**|
> |**tags_input**|*(array)*|Array of tag names, slugs, or IDs. **Default: []**|
> |**tax_input**|*(array)*|Array of taxonomy terms keyed by their taxonomy name. **Default: []**|
> |**meta_input**|*(array)*|Array of post meta values keyed by their post meta key. **Default: []**|
#### wp_error
> **Optional.** *(bool)* Whether to return a WP_Error on failure.  **Default: FALSE**
#### fire_after_hooks
> **Optional.** *(bool)* Whether to fire the after insert hooks.  **Default: TRUE**

### Returns
___
*(int|WP_Error)* The post ID on success. The value 0 or WP_Error on failure.

### Globals
___
#### $wpdb
> *(wpdb)* WordPress database abstraction object.


### See Also
___
* [sanitize_post](sanitize_post)


### Changelog
___

|Version|Description|
|---|---|
|5.6.0|Added the `$fire_after_hooks` parameter.|
|4.4.0|A 'meta_input' array can now be passed to `$postarr` to add post meta data.|
|4.2.0|Support was added for encoding emoji in the post title, content, and excerpt.|
|2.6.0|Added the `$wp_error` parameter to allow a WP_Error to be returned on failure.|
|1.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)