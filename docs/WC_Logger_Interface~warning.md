
# WC_Logger_Interface::warning
___
Adds a warning level message.

### Description
___

```php
public WC_Logger_Interface,warning ( $message, $context = [], string $undefined = NULL, array $undefined = NULL )
```

Exceptional occurrences that are not errors.

Example: Use of deprecated APIs, poor use of an API, undesirable things that are not necessarily wrong.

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