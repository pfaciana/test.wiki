
# wpdb::supports_collation
___
Whether the database supports collation.

### Description
___

```php
public supports_collation (  ) : bool
```

Called when WordPress is generating the table scheme.

Use `wpdb::has_cap( 'collation' )`.

### Returns
___
*(bool)* True if collation is supported, false if version does not

### Deprecated
___
> Deprecated since version 3.5.0  
> Use wpdb::has_cap()


### Changelog
___

|Version|Description|
|---|---|
|2.5.0|@since|



___

[Go back to wpdb](wpdb)