
# current_time
___
Retrieve the current time based on specified type.

### Description
___

```php
current_time ( string $type, int|bool $gmt = 0 ) : int|string
```

The 'mysql' type will return the time in the format for MySQL DATETIME field. The 'timestamp' type will return the current timestamp. Other strings will be interpreted as PHP date formats (e.g. 'Y-m-d').

If $gmt is set to either '1' or 'true', then both types will use GMT time. if $gmt is false, the output is adjusted with the GMT offset in the WordPress option.

### Parameters
___
#### type
> **Required.** *(string)* Type of time to retrieve. Accepts 'mysql', 'timestamp', or PHP date format string (e.g. 'Y-m-d').
#### gmt
> **Optional.** *(int|bool)* Whether to use GMT timezone.  **Default: FALSE**

### Returns
___
*(int|string)* Integer if $type is 'timestamp', string otherwise.

### Changelog
___

|Version|Description|
|---|---|
|1.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)