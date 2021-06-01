
# wp_set_post_terms
___
Set the terms for a post.

### Description
___

```php
wp_set_post_terms ( int $post_id = 0, string|array $tags = '', string $taxonomy = 'post_tag', bool $append = FALSE ) : array|false|WP_Error
```

### Parameters
___
#### post_id
> **Optional.** *(int)* The Post ID. Does not default to the ID of the global $post.  **Default: 0**
#### tags
> **Optional.** *(string|array)* An array of terms to set for the post, or a string of terms separated by commas. Hierarchical taxonomies must always pass IDs rather than names so that children with the same names but different parents aren't confused.  **Default: []**
#### taxonomy
> **Optional.** *(string)* Taxonomy name.  **Default: 'post_tag'**
#### append
> **Optional.** *(bool)* If true, don't delete existing terms, just add on. If false, replace the terms with the new terms.  **Default: FALSE**

### Returns
___
*(array|false|WP_Error)* Array of term taxonomy IDs of affected terms. WP_Error or false on failure.

### See Also
___
* wp_set_object_terms


### Changelog
___

|Version|Description|
|---|---|
|2.8.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)