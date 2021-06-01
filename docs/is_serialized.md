
# is_serialized
___
Check value to find if it was serialized.

### Description
___

```php
is_serialized ( string $data, bool $strict = TRUE ) : bool
```

If $data is not an string, then returned value will always be false. Serialized data is always a string.

### Parameters
___
#### data
> **Required.** *(string)* Value to check to see if was serialized.
#### strict
> **Optional.** *(bool)* Whether to be strict about the end of the string.  **Default: TRUE**

### Returns
___
*(bool)* False if not serialized and true if it was.

### Changelog
___

|Version|Description|
|---|---|
|2.0.5|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)