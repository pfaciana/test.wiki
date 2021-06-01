
# update_postmeta_cache
___
Updates metadata cache for list of post IDs.

### Description
___

```php
update_postmeta_cache ( int[] $post_ids ) : array|false
```

Performs SQL query to retrieve the metadata for the post IDs and updates the metadata cache for the posts. Therefore, the functions, which call this function, do not need to perform SQL queries on their own.

### Parameters
___
#### post_ids
> **Required.** *(int[])* Array of post IDs.

### Returns
___
*(array|false)* An array of metadata on success, false if there is nothing to update.

### Changelog
___

|Version|Description|
|---|---|
|2.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)