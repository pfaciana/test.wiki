
# wpdb::get_col_charset
___
Retrieves the character set for the given column.

### Description
___

```php
public wpdb,get_col_charset ( $table, $column, string $undefined, string $undefined ) : string|false|WP_Error
```

### Parameters
___
#### table
> **Required.**
#### column
> **Required.**
#### undefined
> **Required.** *(string)* Table name.
#### undefined
> **Required.** *(string)* Column name.

### Returns
___
*(string|false|WP_Error)* Column character set as a string. False if the column has no character set. WP_Error object if there was an error.

### Changelog
___

|Version|Description|
|---|---|
|4.2.0|@since|
