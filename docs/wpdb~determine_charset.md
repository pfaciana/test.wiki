
# wpdb::determine_charset
___
Determines the best charset and collation to use given a charset and collation.

### Description
___

```php
public determine_charset ( string $charset, string $collate ) : array
```

For example, when able, utf8mb4 should be used instead of utf8.

### Parameters
___
#### charset
> **Required.** *(string)* The character set to check.
#### collate
> **Required.** *(string)* The collation to check.

### Returns
___
*(array)* The most appropriate character set and collation to use.

### Changelog
___

|Version|Description|
|---|---|
|4.6.0|@since|



___

[Go back to wpdb](wpdb)