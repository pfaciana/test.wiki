
# wpdb::set_charset
___
Sets the connection's character set.

### Description
___

```php
public wpdb,set_charset ( $dbh, $charset = NULL, $collate = NULL, resource $undefined = NULL, string $undefined = NULL, string $undefined = NULL )
```

### Parameters
___
#### dbh
> **Required.**
#### charset
> **Required.**
#### collate
> **Required.**
#### undefined
> **Required.** *(resource)* The resource given by mysql_connect
#### undefined
> **Optional.** *(string)* The character set.  **Default: NULL**
#### undefined
> **Optional.** *(string)* The collation.  **Default: NULL**

### Changelog
___

|Version|Description|
|---|---|
|3.1.0|@since|
