
# get_status_header_desc
___
Retrieve the description for the HTTP status.

### Description
___

```php
get_status_header_desc ( int $code ) : string
```

### Parameters
___
#### code
> **Required.** *(int)* HTTP status code.

### Returns
___
*(string)* Empty string if not found, or description if found.

### Globals
___
#### $wp_header_to_desc
> *(array)*


### Changelog
___

|Version|Description|
|---|---|
|5.1.0|Added status code 103.|
|4.5.0|Added status codes 308, 421, and 451.|
|3.9.0|Added status codes 418, 428, 429, 431, and 511.|
|2.3.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)