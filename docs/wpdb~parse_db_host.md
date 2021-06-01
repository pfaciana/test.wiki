
# wpdb::parse_db_host
___
Parse the DB_HOST setting to interpret it for mysqli_real_connect.

### Description
___

```php
public wpdb,parse_db_host ( $host, string $undefined ) : array|bool
```

mysqli_real_connect doesn't support the host param including a port or socket like mysql_connect does. This duplicates how mysql_connect detects a port and/or socket file.

### Parameters
___
#### host
> **Required.**
#### undefined
> **Required.** *(string)* The DB_HOST setting to parse.

### Returns
___
*(array|bool)* Array containing the host, the port, the socket and whether it is an IPv6 address, in that order. If $host couldn't be parsed, returns false.

### Changelog
___

|Version|Description|
|---|---|
|4.9.0|@since|
