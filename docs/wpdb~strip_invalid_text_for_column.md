
# wpdb::strip_invalid_text_for_column
___
Strips any invalid characters from the string for a given table and column.

### Description
___

```php
public strip_invalid_text_for_column ( string $table, string $column, string $value ) : string|WP_Error
```

### Parameters
___
#### table
> **Required.** *(string)* Table name.
#### column
> **Required.** *(string)* Column name.
#### value
> **Required.** *(string)* The text to check.

### Returns
___
*(string|WP_Error)* The converted string, or a WP_Error object if the conversion fails.

### Changelog
___

|Version|Description|
|---|---|
|4.2.0|@since|



___

[Go back to wpdb](wpdb)