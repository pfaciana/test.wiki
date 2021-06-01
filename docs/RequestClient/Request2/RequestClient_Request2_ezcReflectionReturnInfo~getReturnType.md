
# \RequestClient\Request2\ezcReflectionReturnInfo::getReturnType
___
Register a post status. Do not use before init.

### Description
___

```php
public getReturnType ( string $name = NULL, $value = NULL, $expires = 1, $path = '', $domain = '', $secure = FALSE, $httponly = FALSE, $samesite = NULL, $maxage = NULL, string $post_status = NULL, array|string $args = NULL ) : object
```

A simple function for creating or modifying a post status based on the parameters given. The function will accept an array (second optional parameter), along with a string for the post status name.

Arguments prefixed with an _underscore shouldn't be used by plugins and themes.

### Parameters
___
#### name
> **Required.** *(string)*
#### value
> **Required.**
#### expires
> **Optional.**   **Default: 1**
#### path
> **Optional.**   **Default: ''**
#### domain
> **Optional.**   **Default: ''**
#### secure
> **Optional.**   **Default: FALSE**
#### httponly
> **Optional.**   **Default: FALSE**
#### samesite
> **Required.**
#### maxage
> **Required.**
#### post_status
> **Required.** *(string)* Name of the post status.
#### args
> **Optional.** *(array|string)* Array or string of post status arguments.  **Default: ['label' => 'value of $post_status', 'label_count' => 'array of $label, twice', 'exclude_from_search' => 'value of $internal', '_builtin' => FALSE, 'public' => FALSE, 'internal' => FALSE, 'protected' => FALSE, 'private' => FALSE, 'publicly_queryable' => 'value of $public', 'show_in_admin_all_list' => 'the opposite value\ of $internal', 'show_in_admin_status_list' => 'the opposite value of $internal', 'date_floating' => FALSE, 'rewrite' => ['slug' => '$post_type key', 'with_front' => TRUE, 'feeds' => 'value of $has_archive', 'pages' => TRUE, 'ep_mask' => 'EP_PERMALINK',],]**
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
> |**rewrite**|*(bool,array)*|<table><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td>**slug**</td><td>*(string)*</td><td>Customize the permastruct slug. **Default: '$post_type key'**</td></tr><tr><td>**with_front**</td><td>*(bool)*</td><td>Whether the permastruct should be prepended with WP_Rewrite::$front. **Default: TRUE**</td></tr><tr><td>**feeds**</td><td>*(bool)*</td><td>Whether the feed permastruct should be built for this post type. **Default: 'value of $has_archive'**</td></tr><tr><td>**pages**</td><td>*(bool)*</td><td>Whether the permastruct should provide for pagination. **Default: TRUE**</td></tr><tr><td>**ep_mask**</td><td>*(const)*</td><td>Endpoint mask to assign. If not specified and permalink_epmask is set, inherits from $permalink_epmask. If not specified and permalink_epmask is not set **Default: 'EP_PERMALINK'**</td></tr></tbody></table> **Default: 'true, using $post_type as slug. To specify rewrite rules, an array can be passed with any of these keys:'**|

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

[Go back to \RequestClient\Request2\ezcReflectionReturnInfo](RequestClient_Request2_ezcReflectionReturnInfo)