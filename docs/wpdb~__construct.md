
# wpdb::__construct
___
Connects to the database server and selects a database

### Description
___

```php
public wpdb,__construct ( $dbuser, $dbpassword, $dbname, $dbhost, string $undefined, string $undefined, string $undefined, string $undefined )
```

PHP5 style constructor for compatibility with PHP5. Does the actual setting up of the class properties and connection to the database.

### Parameters
___
#### dbuser
> **Required.**
#### dbpassword
> **Required.**
#### dbname
> **Required.**
#### dbhost
> **Required.**
#### undefined
> **Required.** *(string)* MySQL database user
#### undefined
> **Required.** *(string)* MySQL database password
#### undefined
> **Required.** *(string)* MySQL database name
#### undefined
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
