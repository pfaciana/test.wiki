
# _mce_set_direction
___
Set the localized direction for MCE plugin.

### Description
___

```php
_mce_set_direction ( array $mce_init ) : array
```

Will only set the direction to 'rtl', if the WordPress locale has the text direction set to 'rtl'.

Fills in the 'directionality' setting, enables the 'directionality' plugin, and adds the 'ltr' button to 'toolbar1', formerly 'theme_advanced_buttons1' array keys. These keys are then returned in the $mce_init (TinyMCE settings) array.

### Parameters
___
#### mce_init
> **Required.** *(array)* MCE settings array.

### Returns
___
*(array)* Direction set for 'rtl', if needed by locale.

### Changelog
___

|Version|Description|
|---|---|
|2.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)