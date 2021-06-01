
# wp_send_json_success
___
Send a JSON response back to an Ajax request, indicating success.

### Description
___

```php
wp_send_json_success ( mixed $data = NULL, int $status_code = NULL )
```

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
|3.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)