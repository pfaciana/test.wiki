
# _default_wp_die_handler
___
Kills WordPress execution and display HTML message with error message.

### Description
___

```php
_default_wp_die_handler ( string|WP_Error $message, string $title = '', string|array $args = [] )
```

This is the default handler for wp_die if you want a custom one for your site then you can overload using the {@see 'wp_die_handler'} filter in wp_die().

### Parameters
___
#### message
> **Required.** *(string|WP_Error)* Error message or WP_Error object.
#### title
> **Optional.** *(string)* Error title.  **Default: ''**
#### args
> **Optional.** *(string|array)* Arguments to control behavior.  **Default: []**

### Changelog
___

|Version|Description|
|---|---|
|3.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)