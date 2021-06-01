
# date_i18n
___
Retrieve the date in localized format, based on a sum of Unix timestamp and timezone offset in seconds.

### Description
___

```php
date_i18n ( string $dateformatstring, int|bool $timestamp_with_offset = FALSE, bool $gmt = FALSE ) : string
```

If the locale specifies the locale month and weekday, then the locale will take over the format for the date. If it isn't, then the date format string will be used instead.

### Parameters
___
#### dateformatstring
> **Required.** *(string)* Format to display the date.
#### timestamp_with_offset
> **Optional.** *(int|bool)* A sum of Unix timestamp and timezone offset in seconds.  **Default: FALSE**
#### gmt
> **Optional.** *(bool)* Whether to use GMT timezone. Only applies if timestamp is not provided.  **Default: FALSE**

### Returns
___
*(string)* The date, translated if locale specifies it.

### Globals
___
#### $wp_locale
> *(WP_Locale)*


### Changelog
___

|Version|Description|
|---|---|
|0.71|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)