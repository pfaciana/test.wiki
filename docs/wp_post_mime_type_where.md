
# wp_post_mime_type_where
___
Convert MIME types into SQL.

### Description
___

```php
wp_post_mime_type_where ( string|array $post_mime_types, string $table_alias = '' ) : string
```

### Parameters
___
#### post_mime_types
> **Required.** *(string|array)* List of mime types or comma separated string of mime types.
#### table_alias
> **Optional.** *(string)* Specify a table alias, if needed.  **Default: ''**

### Returns
___
*(string)* The SQL AND clause for mime searching.

### Changelog
___

|Version|Description|
|---|---|
|2.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)