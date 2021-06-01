
# wp_send_json
___
Send a JSON response back to an Ajax request.

### Description
___

```php
wp_send_json ( mixed $response, int $status_code = NULL )
```

### Parameters
___
#### response
> **Required.** *(mixed)* Variable (usually an array or object) to encode as JSON, then print and die.
#### status_code
> **Required.** *(int)* The HTTP status code to output.

### Changelog
___

|Version|Description|
|---|---|
|4.7.0|The `$status_code` parameter was added.|
|3.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)