
# WC_Logger_Interface::error
___
Adds an error level message.

### Description
___

```php
public WC_Logger_Interface,error ( $message, $context = [], string $undefined = NULL, array $undefined = NULL )
```

Runtime errors that do not require immediate action but should typically be logged and monitored.

### Parameters
___
#### message
> **Required.**
#### context
> **Optional.**   **Default: []**
#### undefined
> **Required.** *(string)* Log message.
#### undefined
> **Optional.** *(array)* Additional information for log handlers.  **Default: []**