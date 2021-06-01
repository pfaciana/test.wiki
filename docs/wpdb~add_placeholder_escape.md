
# wpdb::add_placeholder_escape
___
Adds a placeholder escape string, to escape anything that resembles a printf() placeholder.

### Description
___

```php
public wpdb,add_placeholder_escape ( $query, string $undefined ) : string
```

### Parameters
___
#### query
> **Required.**
#### undefined
> **Required.** *(string)* The query to escape.

### Returns
___
*(string)* The query with the placeholder escape string inserted where necessary.

### Changelog
___

|Version|Description|
|---|---|
|4.8.3|@since|
