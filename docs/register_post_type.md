
# register_post_type
___
Registers a post type.

### Description
___

```php
register_post_type ( string $post_type, array|string $args = [] ) : WP_Post_Type|WP_Error
```

Note: Post type registrations should not be hooked before the {@see 'init'} action. Also, any taxonomy connections should be registered via the `$taxonomies` argument to ensure consistency when hooks such as {@see 'parse_query'} or {@see 'pre_get_posts'} are used.

Post types can support any number of built-in core features such as meta boxes, custom fields, post thumbnails, post statuses, comments, and more. See the `$supports` argument for a complete list of supported features.

### Parameters
___
#### post_type
> **Required.** *(string)* Post type key. Must not exceed 20 characters and may only contain lowercase alphanumeric characters, dashes, and underscores. See sanitize_key().
#### args
> **Optional.** *(array|string)* Array or string of arguments for registering a post type.  **Default: ['label' => 'value of $labels["name"]', 'labels' => [], 'description' => 'empty', 'public' => FALSE, 'hierarchical' => FALSE, 'exclude_from_search' => 'the opposite value of $public', 'publicly_queryable' => 'inherited from $public', 'show_ui' => 'value of $public', 'show_in_menu' => 'value of $show_ui', 'show_in_nav_menus' => 'value of $public', 'show_in_admin_bar' => 'value\ of $show_in_menu', 'show_in_rest' => FALSE, 'rest_base' => '$post_type', 'rest_controller_class' => 'WP_REST_Posts_Controller', 'menu_position' => 'null (at the bottom)', 'menu_icon' => 'use the posts icon', 'capability_type' => 'post', 'capabilities' => [], 'map_meta_cap' => FALSE, 'supports' => 'an array containing "title" and "editor"', 'register_meta_box_cb' => NULL, 'taxonomies' => [], 'has_archive' => FALSE, 'rewrite' => ['slug' => '$post_type key', 'with_front' => TRUE, 'feeds' => 'value of $has_archive', 'pages' => TRUE, 'ep_mask' => 'EP_PERMALINK',], 'query_var' => '$post_type\ key. If false, a post type cannot be loaded at\ ?{query_var}={post_slug}. If specified as a string, the query\ ?{query_var_string}={post_slug} will be valid', 'can_export' => TRUE, 'delete_with_user' => NULL, 'template' => [], 'template_lock' => FALSE, '_builtin' => FALSE, '_edit_link' => 'post.php?post=%d',]**
> 
> |Name|Type|Description|
> |---|---|---|
> |**label**|*(string)*|Name of the post type shown in the menu. Usually plural. **Default: 'value of $labels["name"]'**|
> |**labels**|*(array)*|An array of labels for this post type. If not set, post labels are inherited for non-hierarchical types and page labels for hierarchical ones. See get_post_type_labels() for a full list of supported labels.|
> |**description**|*(string)*|A short descriptive summary of what the post type is. **Default: ''**|
> |**public**|*(bool)*|Whether a post type is intended for use publicly either via the admin interface or by front-end users. While the default settings of $exclude_from_search, $publicly_queryable, $show_ui, and $show_in_nav_menus are inherited from public, each does not rely on this relationship and controls a very specific intention. **Default: FALSE**|
> |**hierarchical**|*(bool)*|Whether the post type is hierarchical (e.g. page). **Default: FALSE**|
> |**exclude_from_search**|*(bool)*|Whether to exclude posts with this post type from front end search results. **Default: 'the opposite value of $public'**|
> |**publicly_queryable**|*(bool)*|Whether queries can be performed on the front end for the post type as part of parse_request(). Endpoints would include: ?post_type={post_type_key} ?{post_type_key}={single_post_slug} ?{post_type_query_var}={single_post_slug} If not set **Default: 'inherited from $public'**|
> |**show_ui**|*(bool)*|Whether to generate and allow a UI for managing this post type in the admin. **Default: 'value of $public'**|
> |**show_in_menu**|*(bool,string)*|Where to show the post type in the admin menu. To work, $show_ui must be true. If true, the post type is shown in its own top level menu. If false, no menu is shown. If a string of an existing top level menu (eg. 'tools.php' or 'edit.php?post_type=page'), the post type will be placed as a sub-menu of that. **Default: 'value of $show_ui'**|
> |**show_in_nav_menus**|*(bool)*|Makes this post type available for selection in navigation menus. **Default: 'value of $public'**|
> |**show_in_admin_bar**|*(bool)*|Makes this post type available via the admin bar. **Default: 'value of $show_in_menu'**|
> |**show_in_rest**|*(bool)*|Whether to include the post type in the REST API. Set this to true for the post type to be available in the block editor.|
> |**rest_base**|*(string)*|To change the base url of REST API route. **Default: '$post_type'**|
> |**rest_controller_class**|*(string)*|REST API Controller class name. **Default: 'WP_REST_Posts_Controller'**|
> |**menu_position**|*(int)*|The position in the menu order the post type should appear. To work, $show_in_menu must be true. **Default: 'null (at the bottom)'**|
> |**menu_icon**|*(string)*|The url to the icon to be used for this menu. Pass a base64-encoded SVG using a data URI, which will be colored to match the color scheme -- this should begin with 'data:image/svg+xml;base64,'. Pass the name of a Dashicons helper class to use a font icon, e.g. 'dashicons-chart-pie'. Pass 'none' to leave div.wp-menu-image empty so an icon can be added via CSS. **Default: 'use the posts icon'**|
> |**capability_type**|*(string)*|The string to use to build the read, edit, and delete capabilities. May be passed as an array to allow for alternative plurals when using this argument as a base to construct the capabilities, e.g. array('story', 'stories'). **Default: 'post'**|
> |**capabilities**|*(array)*|Array of capabilities for this post type. $capability_type is used as a base to construct capabilities by default. See get_post_type_capabilities().|
> |**map_meta_cap**|*(bool)*|Whether to use the internal default meta capability handling. **Default: FALSE**|
> |**supports**|*(array)*|Core feature(s) the post type supports. Serves as an alias for calling add_post_type_support() directly. Core features include 'title', 'editor', 'comments', 'revisions', 'trackbacks', 'author', 'excerpt', 'page-attributes', 'thumbnail', 'custom-fields', and 'post-formats'. Additionally, the 'revisions' feature dictates whether the post type will store revisions, and the 'comments' feature dictates whether the comments count will show on the edit screen. A feature can also be specified as an array of arguments to provide additional information about supporting that feature. Example: `array( 'my_feature', array( 'field' => 'value' ) )`. **Default: 'an array containing "title" and "editor"'**|
> |**register_meta_box_cb**|*(callable)*|Provide a callback function that sets up the meta boxes for the edit form. Do remove_meta_box() and add_meta_box() calls in the callback. **Default: NULL**|
> |**taxonomies**|*(array)*|An array of taxonomy identifiers that will be registered for the post type. Taxonomies can be registered later with register_taxonomy() or register_taxonomy_for_object_type(). **Default: []**|
> |**has_archive**|*(bool,string)*|Whether there should be post type archives, or if a string, the archive slug to use. Will generate the proper rewrite rules if $rewrite is enabled. **Default: FALSE**|
> |**rewrite**|*(bool,array)*|<table><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody><tr><td>**slug**</td><td>*(string)*</td><td>Customize the permastruct slug. **Default: '$post_type key'**</td></tr><tr><td>**with_front**</td><td>*(bool)*</td><td>Whether the permastruct should be prepended with WP_Rewrite::$front. **Default: TRUE**</td></tr><tr><td>**feeds**</td><td>*(bool)*</td><td>Whether the feed permastruct should be built for this post type. **Default: 'value of $has_archive'**</td></tr><tr><td>**pages**</td><td>*(bool)*</td><td>Whether the permastruct should provide for pagination. **Default: TRUE**</td></tr><tr><td>**ep_mask**</td><td>*(const)*</td><td>Endpoint mask to assign. If not specified and permalink_epmask is set, inherits from $permalink_epmask. If not specified and permalink_epmask is not set **Default: 'EP_PERMALINK'**</td></tr></tbody></table> **Default: 'true, using $post_type as slug. To specify rewrite rules, an array can be passed with any of these keys:'**|
> |**query_var**|*(string,bool)*|Sets the query_var key for this post type. **Default: '$post_type key. If false, a post type cannot be loaded at ?{query_var}={post_slug}. If specified as a string, the query ?{query_var_string}={post_slug} will be valid'**|
> |**can_export**|*(bool)*|Whether to allow this post type to be exported. **Default: TRUE**|
> |**delete_with_user**|*(bool)*|Whether to delete posts of this type when deleting a user. - If true, posts of this type belonging to the user will be moved to Trash when the user is deleted. - If false, posts of this type belonging to the user will *not* be trashed or deleted. - If not set (the default), posts are trashed if post type supports the 'author' feature. Otherwise posts are not trashed or deleted. **Default: NULL**|
> |**template**|*(array)*|Array of blocks to use as the default initial state for an editor session. Each item should be an array containing block name and optional attributes. **Default: []**|
> |**template_lock**|*(string,false)*|Whether the block template should be locked if $template is set. - If set to 'all', the user is unable to insert new blocks, move existing blocks and delete blocks. - If set to 'insert', the user is able to move existing blocks but is unable to insert new blocks and delete blocks. **Default: FALSE**|
> |**_builtin**|*(bool)*|FOR INTERNAL USE ONLY! True if this post type is a native or "built-in" post_type. **Default: FALSE**|
> |**_edit_link**|*(string)*|FOR INTERNAL USE ONLY! URL segment to use for edit link of this post type. **Default: 'post.php?post=%d'**|

### Returns
___
*(WP_Post_Type|WP_Error)* The registered post type object on success, WP_Error object on failure.

### Globals
___
#### $wp_post_types
> *(array)* List of post types.


### Changelog
___

|Version|Description|
|---|---|
|5.3.0|The `supports` argument will now accept an array of arguments for a feature.|
|5.0.0|The `template` and `template_lock` arguments were added.|
|4.7.0|Introduced `show_in_rest`, `rest_base` and `rest_controller_class` arguments to register the post type in REST API.|
|4.6.0|Post type object returned is now an instance of `WP_Post_Type`.|
|4.4.0|The `show_ui` argument is now enforced on the post type listing screen and post editing screen.|
|3.0.0|The `show_ui` argument is now enforced on the new post screen.|
|2.9.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)