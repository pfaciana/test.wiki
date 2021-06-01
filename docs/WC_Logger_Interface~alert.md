
# WC_Logger_Interface::alert
___
Adds an alert level message.

### Description
___

```php
public alert ( string $message, array $context = [] )
```

Action must be taken immediately. Example: Entire website down, database unavailable, etc.

### Parameters
___
#### message
> **Required.** *(string)* Log message.
#### context
> **Optional.** *(array)* Additional information for log handlers.  **Default: []**