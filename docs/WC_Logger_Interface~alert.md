
# WC_Logger_Interface::alert
___
Adds an alert level message.

### Description
___

```php
public WC_Logger_Interface,alert ( $message, $context = [], string $undefined = NULL, array $undefined = NULL )
```

Action must be taken immediately. Example: Entire website down, database unavailable, etc.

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