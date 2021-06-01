
# get_post_type_labels
___
Builds an object with all post type labels out of a post type object.

### Description
___

```php
get_post_type_labels ( object|WP_Post_Type $post_type_object ) : object
```

Accepted keys of the label array in the post type object:

- `name` - General name for the post type, usually plural. The same and overridden by `$post_type_object->label`.

### Parameters
___
#### post_type_object
> **Required.** *(object|WP_Post_Type)* Post type object.

### Returns
___
*(object)* Object with all the labels as member variables.

### Changelog
___

|Version|Description|
|---|---|
|5.0.0|Added the `item_published`, `item_published_privately`, `item_reverted_to_draft`, `item_scheduled`, and `item_updated` labels.|
|4.7.0|Added the `view_items` and `attributes` labels.|
|4.6.0|Converted the `$post_type` parameter to accept a `WP_Post_Type` object.|
|4.4.0|Added the `archives`, `insert_into_item`, `uploaded_to_this_item`, `filter_items_list`, `items_list_navigation`, and `items_list` labels.|
|4.3.0|Added the `featured_image`, `set_featured_image`, `remove_featured_image`, and `use_featured_image` labels.|
|3.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)