
# register_post_status
___
Register a post status. Do not use before init.

### Description
___

```php
register_post_status ( string $post_status, array|string $args = [] ) : object
```

A simple function for creating or modifying a post status based on the parameters given. The function will accept an array (second optional parameter), along with a string for the post status name.

Arguments prefixed with an _underscore shouldn't be used by plugins and themes.

### Parameters
___
#### post_status
> **Required.** *(string)* Name of the post status.
#### args
> **Optional.** *(array|string)* Array or string of post status arguments.  **Default: ['label' => 'value of $post_status', 'label_count' => 'array of $label, twice', 'exclude_from_search' => 'value of $internal', '_builtin' => FALSE, 'public' => FALSE, 'internal' => FALSE, 'protected' => FALSE, 'private' => FALSE, 'publicly_queryable' => 'value of $public', 'show_in_admin_all_list' => 'the opposite value\ of $internal', 'show_in_admin_status_list' => 'the opposite value of $internal', 'date_floating' => FALSE,]**
> 
> |Name|Type|Description|
> |---|---|---|
> |**label**|*(bool,string)*|A descriptive name for the post status marked for translation. **Default: 'value of $post_status'**|
> |**label_count**|*(bool,array)*|Descriptive text to use for nooped plurals. **Default: 'array of $label, twice'**|
> |**exclude_from_search**|*(bool)*|Whether to exclude posts with this post status from search results. **Default: 'value of $internal'**|
> |**_builtin**|*(bool)*|Whether the status is built-in. Core-use only. **Default: FALSE**|
> |**public**|*(bool)*|Whether posts of this status should be shown in the front end of the site. **Default: FALSE**|
> |**internal**|*(bool)*|Whether the status is for internal use only. **Default: FALSE**|
> |**protected**|*(bool)*|Whether posts with this status should be protected. **Default: FALSE**|
> |**private**|*(bool)*|Whether posts with this status should be private. **Default: FALSE**|
> |**publicly_queryable**|*(bool)*|Whether posts with this status should be publicly- queryable. **Default: 'value of $public'**|
> |**show_in_admin_all_list**|*(bool)*|Whether to include posts in the edit listing for their post type. **Default: 'the opposite value of $internal'**|
> |**show_in_admin_status_list**|*(bool)*|Show in the list of statuses with post counts at the top of the edit listings, e.g. All (12) | Published (9) | My Custom Status (2) **Default: 'the opposite value of $internal'**|
> |**date_floating**|*(bool)*|Whether the post has a floating creation date. **Default: FALSE**|

### Returns
___
*(object)*

### Globals
___
#### $wp_post_statuses
> *(array)* Inserts new post status object into the list


### Changelog
___

|Version|Description|
|---|---|
|3.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)