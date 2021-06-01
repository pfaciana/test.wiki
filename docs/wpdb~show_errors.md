
# wpdb::show_errors
___
Enables showing of database errors.

### Description
___

```php
public wpdb,show_errors ( $show = TRUE, bool $undefined = NULL ) : bool
```

This function should be used only to enable showing of errors. wpdb::hide_errors() should be used instead for hiding of errors. However, this function can be used to enable and disable showing of database errors.

### Parameters
___
#### show
> **Optional.**   **Default: TRUE**
#### undefined
> **Required.** *(bool)* Whether to show or hide errors

### Returns
___
*(bool)* Old value for showing errors.

### See Also
___
* wpdb::hide_errors


### Changelog
___

|Version|Description|
|---|---|
|0.71|@since|
