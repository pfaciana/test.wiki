
# wp_maybe_decline_date
___
Determines if the date should be declined.

### Description
___

```php
wp_maybe_decline_date ( string $date ) : string
```

If the locale specifies that month names require a genitive case in certain formats (like 'j F Y'), the month name will be replaced with a correct form.

### Parameters
___
#### date
> **Required.** *(string)* Formatted date string.

### Returns
___
*(string)* The date, declined if locale specifies it.

### Globals
___
#### $wp_locale
> *(WP_Locale)*


### Changelog
___

|Version|Description|
|---|---|
|4.4.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)