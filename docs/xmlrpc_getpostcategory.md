
# xmlrpc_getpostcategory
___
Retrieve the post category or categories from XMLRPC XML.

### Description
___

```php
xmlrpc_getpostcategory ( string $content ) : string|array
```

If the category element is not found, then the default post category will be used. The return type then would be what $post_default_category. If the category is found, then it will always be an array.

### Parameters
___
#### content
> **Required.** *(string)* XMLRPC XML Request content

### Returns
___
*(string|array)* List of categories or category name.

### Globals
___
#### $post_default_category
> *(string)* post category.  **Default: 'XML-RPC'**


### Changelog
___

|Version|Description|
|---|---|
|0.71|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)