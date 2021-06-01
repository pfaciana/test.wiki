
# wpdb::get_col_charset
___
Retrieves the character set for the given column.

### Description
___

```php
public get_col_charset ( string $table, string $column ) : string|false|WP_Error
```

### Parameters
___
#### table
> **Required.** *(string)* Table name.
#### column
> **Required.** *(string)* Column name.

### Returns
___
*(string|false|WP_Error)* Column character set as a string. False if the column has no character set. WP_Error object if there was an error.

### Changelog
___

|Version|Description|
|---|---|
|4.2.0|@since|



___

[Go back to wpdb](wpdb)