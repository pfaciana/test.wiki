
# _wp_json_sanity_check
___
Perform sanity checks on data that shall be encoded to JSON.

### Description
___

```php
_wp_json_sanity_check ( mixed $data, int $depth ) : mixed
```

### Parameters
___
#### data
> **Required.** *(mixed)* Variable (usually an array or object) to encode as JSON.
#### depth
> **Required.** *(int)* Maximum depth to walk through $data. Must be greater than 0.

### Returns
___
*(mixed)* The sanitized data that shall be encoded to JSON.

### See Also
___
* [wp_json_encode](wp_json_encode)


### Changelog
___

|Version|Description|
|---|---|
|4.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)