
# wpdb::delete
___
Delete a row in the table

### Description
___

```php
public wpdb,delete ( $table, $where, $where_format = NULL, string $undefined = NULL, array $undefined = NULL, array|string $undefined = NULL ) : int|false
```

wpdb::delete( 'table', array( 'ID' => 1 ) ) wpdb::delete( 'table', array( 'ID' => 1 ), array( '%d' ) )

### Parameters
___
#### table
> **Required.**
#### where
> **Required.**
#### where_format
> **Required.**
#### undefined
> **Required.** *(string)* Table name
#### undefined
> **Required.** *(array)* A named array of WHERE clauses (in column => value pairs). Multiple clauses will be joined with ANDs. Both $where columns and $where values should be "raw". Sending a null value will create an IS NULL comparison - the corresponding format will be ignored in this case.
#### undefined
> **Optional.** *(array|string)* An array of formats to be mapped to each of the values in $where. If string, that format will be used for all of the items in $where. A format is one of '%d', '%f', '%s' (integer, float, string). If omitted, all values in $where will be treated as strings unless otherwise specified in wpdb::$field_types.  **Default: []**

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
|3.4.0|@since|
