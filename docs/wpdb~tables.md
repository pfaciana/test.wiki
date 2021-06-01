
# wpdb::tables
___
Returns an array of WordPress tables.

### Description
___

```php
public wpdb,tables ( $scope = 'all', $prefix = TRUE, $blog_id = 0, string $undefined = NULL, bool $undefined = NULL, int $undefined = NULL ) : array
```

Also allows for the CUSTOM_USER_TABLE and CUSTOM_USER_META_TABLE to override the WordPress users and usermeta tables that would otherwise be determined by the prefix.

The scope argument can take one of the following:

'all' - returns 'all' and 'global' tables. No old tables are returned. 'blog' - returns the blog-level tables for the queried blog. 'global' - returns the global tables for the installation, returning multisite tables only if running multisite. 'ms_global' - returns the multisite global tables, regardless if current installation is multisite. 'old' - returns tables which are deprecated.

### Parameters
___
#### scope
> **Optional.**   **Default: 'all'**
#### prefix
> **Optional.**   **Default: TRUE**
#### blog_id
> **Optional.**   **Default: 0**
#### undefined
> **Optional.** *(string)* Can be all, global, ms_global, blog, or old tables.  **Default: 'all'**
#### undefined
> **Optional.** *(bool)* Whether to include table prefixes.  **Default: 'true. If blog prefix is requested, then the custom users and usermeta tables will be mapped'**
#### undefined
> **Optional.** *(int)* The blog_id to prefix.  **Default: 'wpdb::$blogid. Used only when prefix is requested'**

### Returns
___
*(array)* Table names. When a prefix is requested, the key is the unprefixed table name.

### Usage
___
#### Uses
* [wpdb::tables](false)
* [wpdb::old_tables](false)
* [wpdb::global_tables](false)
* [wpdb::ms_global_tables](false)


### Changelog
___

|Version|Description|
|---|---|
|3.0.0|@since|
