
# get_page_hierarchy
___
Order the pages with children under parents in a flat list.

### Description
___

```php
get_page_hierarchy ( WP_Post[] &$pages, int $page_id = 0 ) : string[]
```

It uses auxiliary structure to hold parent-children relationships and runs in O(N) complexity

### Parameters
___
#### &pages
> **Required.** *(WP_Post[])* Posts array (passed by reference).
#### page_id
> **Optional.** *(int)* Parent page ID.  **Default: 0**

### Returns
___
*(string[])* Array of post names keyed by ID and arranged by hierarchy. Children immediately follow their parents.

### Changelog
___

|Version|Description|
|---|---|
|2.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)