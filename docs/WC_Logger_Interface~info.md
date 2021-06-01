
# WC_Logger_Interface::info
___
Adds a info level message.

### Description
___

```php
public WC_Logger_Interface,info ( $message, $context = [], string $undefined = NULL, array $undefined = NULL )
```

Interesting events. Example: User logs in, SQL logs.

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