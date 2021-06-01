
# wpdb::update
___
Update a row in the table

### Description
___

```php
public update ( string $table, array $data, array $where, array|string $format = NULL, array|string $where_format = NULL ) : int|false
```

wpdb::update( 'table', array( 'column' => 'foo', 'field' => 'bar' ), array( 'ID' => 1 ) ) wpdb::update( 'table', array( 'column' => 'foo', 'field' => 1337 ), array( 'ID' => 1 ), array( '%s', '%d' ), array( '%d' ) )

### Parameters
___
#### table
> **Required.** *(string)* Table name
#### data
> **Required.** *(array)* Data to update (in column => value pairs). Both $data columns and $data values should be "raw" (neither should be SQL escaped). Sending a null value will cause the column to be set to NULL - the corresponding format is ignored in this case.
#### where
> **Required.** *(array)* A named array of WHERE clauses (in column => value pairs). Multiple clauses will be joined with ANDs. Both $where columns and $where values should be "raw". Sending a null value will create an IS NULL comparison - the corresponding format will be ignored in this case.
#### format
> **Optional.** *(array|string)* An array of formats to be mapped to each of the values in $data. If string, that format will be used for all of the values in $data. A format is one of '%d', '%f', '%s' (integer, float, string). If omitted, all values in $data will be treated as strings unless otherwise specified in wpdb::$field_types.  **Default: NULL**
#### where_format
> **Optional.** *(array|string)* An array of formats to be mapped to each of the values in $where. If string, that format will be used for all of the items in $where. A format is one of '%d', '%f', '%s' (integer, float, string). If omitted, all values in $where will be treated as strings.  **Default: NULL**

### Returns
___
*(int|false)* The number of rows updated, or false on error.

### See Also
___
* wpdb::prepare
* wpdb::field_types
* wp_set_wpdb_vars


### Changelog
___

|Version|Description|
|---|---|
|2.5.0|@since|



___

[Go back to wpdb](wpdb)