
# wpdb::strip_invalid_text_for_column
___
Strips any invalid characters from the string for a given table and column.

### Description
___

```php
public wpdb,strip_invalid_text_for_column ( $table, $column, $value, string $undefined, string $undefined, string $undefined ) : string|WP_Error
```

### Parameters
___
#### table
> **Required.**
#### column
> **Required.**
#### value
> **Required.**
#### undefined
> **Required.** *(string)* Table name.
#### undefined
> **Required.** *(string)* Column name.
#### undefined
> **Required.** *(string)* The text to check.

### Returns
___
*(string|WP_Error)* The converted string, or a WP_Error object if the conversion fails.

### Changelog
___

|Version|Description|
|---|---|
|4.2.0|@since|
