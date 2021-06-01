
# mysql2date
___
Convert given date string into a different format.

### Description
___

```php
mysql2date ( string $format, string $date, bool $translate = TRUE ) : string|int|bool
```

$format should be either a PHP date format string, e.g. 'U' for a Unix timestamp, or 'G' for a Unix timestamp assuming that $date is GMT.

If $translate is true then the given date and format string will be passed to date_i18n() for translation.

### Parameters
___
#### format
> **Required.** *(string)* Format of the date to return.
#### date
> **Required.** *(string)* Date string to convert.
#### translate
> **Optional.** *(bool)* Whether the return date should be translated.  **Default: TRUE**

### Returns
___
*(string|int|bool)* Formatted date string or Unix timestamp. False if $date is empty.

### Changelog
___

|Version|Description|
|---|---|
|0.71|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)