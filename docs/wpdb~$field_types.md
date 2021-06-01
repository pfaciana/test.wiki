
# wpdb::$field_types
___
Format specifiers for DB columns. Columns not listed here default to %s. Initialized during WP load.

### Description
___

```php
public array $field_types = [];
```

Keys are column names, values are format types: 'ID' => '%d'

### See Also
___
* wpdb::prepare
* wpdb::insert
* wpdb::update
* wpdb::delete
* wp_set_wpdb_vars


### Changelog
___

|Version|Description|
|---|---|
|2.8.0|@since|



___

[Go back to wpdb](wpdb)