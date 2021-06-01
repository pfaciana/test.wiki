
# wp_send_json_error
___
Send a JSON response back to an Ajax request, indicating failure.

### Description
___

```php
wp_send_json_error ( mixed $data = NULL, int $status_code = NULL )
```

If the `$data` parameter is a WP_Error object, the errors within the object are processed and output as an array of error codes and corresponding messages. All other types are output without further processing.

### Parameters
___
#### data
> **Required.** *(mixed)* Data to encode as JSON, then print and die.
#### status_code
> **Required.** *(int)* The HTTP status code to output.

### Changelog
___

|Version|Description|
|---|---|
|4.7.0|The `$status_code` parameter was added.|
|4.1.0|The `$data` parameter is now processed if a WP_Error object is passed in.|
|3.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)