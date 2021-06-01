
# _scalar_wp_die_handler
___
Kill WordPress execution.

### Description
___

```php
_scalar_wp_die_handler ( string $message = '', string $title = '', string|array $args = [] )
```

This is the handler for wp_die when processing APP requests.

### Parameters
___
#### message
> **Optional.** *(string)* Response to print.  **Default: ''**
#### title
> **Optional.** *(string)* Error title (unused).  **Default: ''**
#### args
> **Optional.** *(string|array)* Arguments to control behavior.  **Default: []**

### Changelog
___

|Version|Description|
|---|---|
|5.1.0|Added the $title and $args parameters.|
|3.4.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)