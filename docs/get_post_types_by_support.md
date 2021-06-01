
# get_post_types_by_support
___
Retrieves a list of post type names that support a specific feature.

### Description
___

```php
get_post_types_by_support ( array|string $feature, string $operator = 'and' ) : string[]
```

### Parameters
___
#### feature
> **Required.** *(array|string)* Single feature or an array of features the post types should support.
#### operator
> **Optional.** *(string)* The logical operation to perform. 'or' means only one element from the array needs to match; 'and' means all elements must match; 'not' means no elements may match.  **Default: 'and'**

### Returns
___
*(string[])* A list of post type names.

### Globals
___
#### $_wp_post_type_features
> *(array)* Post type features


### Changelog
___

|Version|Description|
|---|---|
|4.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)