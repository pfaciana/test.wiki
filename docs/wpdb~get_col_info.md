
# wpdb::get_col_info
___
Retrieve column metadata from the last query.

### Description
___

```php
public get_col_info ( string $info_type = 'name', int $col_offset = -1 ) : mixed
```

### Parameters
___
#### info_type
> **Optional.** *(string)* Type one of name, table, def, max_length, not_null, primary_key, multiple_key, unique_key, numeric, blob, type, unsigned, zerofill  **Default: 'name'**
#### col_offset
> **Optional.** *(int)* 0: col name. 1: which table the col's in. 2: col's max length. 3: if the col is numeric. 4: col's type  **Default: -1**

### Returns
___
*(mixed)* Column Results

### Changelog
___

|Version|Description|
|---|---|
|0.71|@since|



___

[Go back to wpdb](wpdb)