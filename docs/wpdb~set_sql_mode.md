
# wpdb::set_sql_mode
___
Change the current SQL mode, and ensure its WordPress compatibility.

### Description
___

```php
public wpdb,set_sql_mode ( $modes = [], array $undefined = NULL )
```

If no modes are passed, it will ensure the current MySQL server modes are compatible.

### Parameters
___
#### modes
> **Optional.**   **Default: []**
#### undefined
> **Optional.** *(array)* A list of SQL modes to set.  **Default: []**

### Changelog
___

|Version|Description|
|---|---|
|3.9.0|@since|
