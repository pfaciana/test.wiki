
# wp_match_mime_types
___
Check a MIME-Type against a list.

### Description
___

```php
wp_match_mime_types ( string|array $wildcard_mime_types, string|array $real_mime_types ) : array
```

If the wildcard_mime_types parameter is a string, it must be comma separated list. If the real_mime_types is a string, it is also comma separated to create the list.

### Parameters
___
#### wildcard_mime_types
> **Required.** *(string|array)* Mime types, e.g. audio/mpeg or image (same as image/*) or flash (same as *flash*).
#### real_mime_types
> **Required.** *(string|array)* Real post mime type values.

### Returns
___
*(array)* array(wildcard=>array(real types)).

### Changelog
___

|Version|Description|
|---|---|
|2.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)