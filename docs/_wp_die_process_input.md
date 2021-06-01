
# _wp_die_process_input
___
Processes arguments passed to {@see wp_die()} consistently for its handlers.

### Description
___

```php
_wp_die_process_input ( string $message, string $title = '', string|array $args = [] ) : array
```

### Parameters
___
#### message
> **Required.** *(string)* Error message.
#### title
> **Optional.** *(string)* Error title.  **Default: ''**
#### args
> **Optional.** *(string|array)* Arguments to control behavior.  **Default: []**

### Returns
___
*(array)* List of processed $message string, $title string, and $args array.

### Changelog
___

|Version|Description|
|---|---|
|5.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)