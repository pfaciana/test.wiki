
# get_posts
___
Retrieves an array of the latest posts, or posts matching the given criteria.

### Description
___

```php
get_posts ( array $args = NULL ) : WP_Post[]|int[]
```

The defaults are as follows:

### Parameters
___
#### args
> **Optional.** *(array)* Arguments to retrieve posts. See WP_Query::parse_query() for all available arguments.  **Default: ['numberposts' => 5, 'category' => 0, 'include' => [], 'exclude' => [], 'suppress_filters' => TRUE,]**
> 
> |Name|Type|Description|
> |---|---|---|
> |**numberposts**|*(int)*|Total number of posts to retrieve. Is an alias of $posts_per_page in WP_Query. Accepts -1 for all. **Default: 5**|
> |**category**|*(int,string)*|Category ID or comma-separated list of IDs (this or any children). Is an alias of $cat in WP_Query. **Default: 0**|
> |**include**|*(array)*|An array of post IDs to retrieve, sticky posts will be included. Is an alias of $post__in in WP_Query. **Default: []**|
> |**exclude**|*(array)*|An array of post IDs not to retrieve. **Default: []**|
> |**suppress_filters**|*(bool)*|Whether to suppress filters. **Default: TRUE**|

### Returns
___
*(WP_Post[]|int[])* Array of post objects or post IDs.

### See Also
___
* WP_Query::parse_query


### Changelog
___

|Version|Description|
|---|---|
|1.2.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)