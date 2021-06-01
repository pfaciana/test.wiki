
# wpdb::get_col_length
___
Retrieve the maximum string length allowed in a given column. The length may either be specified as a byte length or a character length.

### Description
___

```php
public get_col_length ( string $table, string $column ) : array|false|WP_Error
```

### Parameters
___
#### table
> **Required.** *(string)* Table name.
#### column
> **Required.** *(string)* Column name.

### Returns
___
*(array|false|WP_Error)* array( 'length' => (int), 'type' => 'byte' | 'char' ) false if the column has no length (for example, numeric column) WP_Error object if there was an error.

### Changelog
___

|Version|Description|
|---|---|
|4.2.1|@since|



___

[Go back to wpdb](wpdb)