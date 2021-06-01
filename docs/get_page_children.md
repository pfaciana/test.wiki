
# get_page_children
___
Identify descendants of a given page ID in a list of page objects.

### Description
___

```php
get_page_children ( int $page_id, array $pages ) : array
```

Descendants are identified from the `$pages` array passed to the function. No database queries are performed.

### Parameters
___
#### page_id
> **Required.** *(int)* Page ID.
#### pages
> **Required.** *(array)* List of page objects from which descendants should be identified.

### Returns
___
*(array)* List of page children.

### Changelog
___

|Version|Description|
|---|---|
|1.5.1|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)