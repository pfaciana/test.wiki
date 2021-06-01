
# wpdb::_insert_replace_helper
___
Helper function for insert and replace.

### Description
___

```php
public wpdb,_insert_replace_helper ( $table, $data, $format = NULL, $type = 'INSERT', string $undefined = NULL, array $undefined = NULL, array|string $undefined = NULL, string $undefined = NULL ) : int|false
```

Runs an insert or replace query based on $type argument.

### Parameters
___
#### table
> **Required.**
#### data
> **Required.**
#### format
> **Required.**
#### type
> **Optional.**   **Default: 'INSERT'**
#### undefined
> **Required.** *(string)* Table name
#### undefined
> **Required.** *(array)* Data to insert (in column => value pairs). Both $data columns and $data values should be "raw" (neither should be SQL escaped). Sending a null value will cause the column to be set to NULL - the corresponding format is ignored in this case.
#### undefined
> **Optional.** *(array|string)* An array of formats to be mapped to each of the value in $data. If string, that format will be used for all of the values in $data. A format is one of '%d', '%f', '%s' (integer, float, string). If omitted, all values in $data will be treated as strings unless otherwise specified in wpdb::$field_types.  **Default: []**
#### undefined
> **Optional.** *(string)* What type of operation is this? INSERT or REPLACE.  **Default: 'INSERT'**

### Returns
___
*(int|false)* The number of rows affected, or false on error.

### See Also
___
* wpdb::prepare
* wpdb::field_types
* wp_set_wpdb_vars


### Changelog
___

|Version|Description|
|---|---|
|3.0.0|@since|
