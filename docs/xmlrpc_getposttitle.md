
# xmlrpc_getposttitle
___
Retrieve post title from XMLRPC XML.

### Description
___

```php
xmlrpc_getposttitle ( string $content ) : string
```

If the title element is not part of the XML, then the default post title from the $post_default_title will be used instead.

### Parameters
___
#### content
> **Required.** *(string)* XMLRPC XML Request content

### Returns
___
*(string)* Post title

### Globals
___
#### $post_default_title
> *(string)* post title.  **Default: 'XML-RPC'**


### Changelog
___

|Version|Description|
|---|---|
|0.71|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)