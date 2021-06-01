
# get_pages
___
Retrieve an array of pages (or hierarchical post type items).

### Description
___

```php
get_pages ( array|string $args = [] ) : array|false
```

### Parameters
___
#### args
> **Optional.** *(array|string)* Array or string of arguments to retrieve pages.  **Default: ['child_of' => '0, or no restriction', 'sort_order' => 'ASC', 'sort_column' => 'post_title', 'hierarchical' => TRUE, 'exclude' => [], 'include' => [], 'meta_key' => 'empty', 'meta_value' => 'empty', 'authors' => 'empty', 'parent' => '-1, or no restriction', 'exclude_tree' => [], 'number' => '0, or all pages', 'offset' => 0, 'post_type' => 'page', 'post_status' => 'publish',]**
> 
> |Name|Type|Description|
> |---|---|---|
> |**child_of**|*(int)*|Page ID to return child and grandchild pages of. Note: The value of `$hierarchical` has no bearing on whether `$child_of` returns hierarchical results. **Default: '0, or no restriction'**|
> |**sort_order**|*(string)*|How to sort retrieved pages. Accepts 'ASC', 'DESC'. **Default: 'ASC'**|
> |**sort_column**|*(string)*|What columns to sort pages by, comma-separated. Accepts 'post_author', 'post_date', 'post_title', 'post_name', 'post_modified', 'menu_order', 'post_modified_gmt', 'post_parent', 'ID', 'rand', 'comment_count'. 'post_' can be omitted for any values that start with it. **Default: 'post_title'**|
> |**hierarchical**|*(bool)*|Whether to return pages hierarchically. If false in conjunction with `$child_of` also being false, both arguments will be disregarded. **Default: TRUE**|
> |**exclude**|*(array)*|Array of page IDs to exclude. **Default: []**|
> |**include**|*(array)*|Array of page IDs to include. Cannot be used with `$child_of`, `$parent`, `$exclude`, `$meta_key`, `$meta_value`, or `$hierarchical`. **Default: []**|
> |**meta_key**|*(string)*|Only include pages with this meta key. **Default: ''**|
> |**meta_value**|*(string)*|Only include pages with this meta value. Requires `$meta_key`. **Default: ''**|
> |**authors**|*(string)*|A comma-separated list of author IDs. **Default: ''**|
> |**parent**|*(int)*|Page ID to return direct children of. **Default: '-1, or no restriction'**|
> |**exclude_tree**|*(string,array)*|Comma-separated string or array of page IDs to exclude. **Default: []**|
> |**number**|*(int)*|The number of pages to return. **Default: '0, or all pages'**|
> |**offset**|*(int)*|The number of pages to skip before returning. Requires `$number`. **Default: 0**|
> |**post_type**|*(string)*|The post type to query. **Default: 'page'**|
> |**post_status**|*(string,array)*|A comma-separated list or array of post statuses to include. **Default: 'publish'**|

### Returns
___
*(array|false)* Array of pages matching defaults or `$args`.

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