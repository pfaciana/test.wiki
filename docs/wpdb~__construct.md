
# wpdb::__construct
___
Connects to the database server and selects a database

### Description
___

```php
public __construct ( string $dbuser, string $dbpassword, string $dbname, string $dbhost )
```

PHP5 style constructor for compatibility with PHP5. Does the actual setting up of the class properties and connection to the database.

### Parameters
___
#### dbuser
> **Required.** *(string)* MySQL database user
#### dbpassword
> **Required.** *(string)* MySQL database password
#### dbname
> **Required.** *(string)* MySQL database name
#### dbhost
> **Required.** *(string)* MySQL database host

### Globals
___
#### $wp_version
> *(string)*


### See Also
___
* [https://core.trac.wordpress.org/ticket/3354](https://core.trac.wordpress.org/ticket/3354)


### Changelog
___

|Version|Description|
|---|---|
|2.0.8|@since|



___

[Go back to wpdb](wpdb)