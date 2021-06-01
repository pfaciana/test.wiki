
# WC_Logger_Interface::critical
___
Adds a critical level message.

### Description
___

```php
public WC_Logger_Interface,critical ( $message, $context = [], string $undefined = NULL, array $undefined = NULL )
```

Critical conditions. Example: Application component unavailable, unexpected exception.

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