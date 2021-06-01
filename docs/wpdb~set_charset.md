
# wpdb::set_charset
___
Sets the connection's character set.

### Description
___

```php
public set_charset ( resource $dbh, string $charset = NULL, string $collate = NULL )
```

### Parameters
___
#### dbh
> **Required.** *(resource)* The resource given by mysql_connect
#### charset
> **Optional.** *(string)* The character set.  **Default: NULL**
#### collate
> **Optional.** *(string)* The collation.  **Default: NULL**

### Changelog
___

|Version|Description|
|---|---|
|3.1.0|@since|



___

[Go back to wpdb](wpdb)