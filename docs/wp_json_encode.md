
# wp_json_encode
___
Encode a variable into JSON, with some sanity checks.

### Description
___

```php
wp_json_encode ( mixed $data, int $options = 0, int $depth = 512 ) : string|false
```

### Parameters
___
#### data
> **Required.** *(mixed)* Variable (usually an array or object) to encode as JSON.
#### options
> **Optional.** *(int)* Options to be passed to json_encode().  **Default: 0**
#### depth
> **Optional.** *(int)* Maximum depth to walk through $data. Must be greater than 0.  **Default: 512**

### Returns
___
*(string|false)* The JSON encoded string, or false if it cannot be encoded.

### Changelog
___

|Version|Description|
|---|---|
|4.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)