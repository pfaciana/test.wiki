
# wpdb::$is_mysql
___
Whether MySQL is used as the database engine.

### Description
___

```php
public bool $is_mysql ;
```

Set in WPDB::db_connect() to true, by default. This is used when checking against the required MySQL version for WordPress. Normally, a replacement database drop-in (db.php) will skip these checks, but setting this to true will force the checks to occur.

### Changelog
___

|Version|Description|
|---|---|
|3.3.0|@since|



___

[Go back to wpdb](wpdb)