
# _deprecated_hook
___
Marks a deprecated action or filter hook as deprecated and throws a notice.

### Description
___

```php
_deprecated_hook ( string $hook, string $version, string $replacement = NULL, string $message = NULL )
```

Use the {@see 'deprecated_hook_run'} action to get the backtrace describing where the deprecated hook was called.

### Parameters
___
#### hook
> **Required.** *(string)* The hook that was used.
#### version
> **Required.** *(string)* The version of WordPress that deprecated the hook.
#### replacement
> **Optional.** *(string)* The hook that should have been used.  **Default: NULL**
#### message
> **Optional.** *(string)* A message regarding the change.  **Default: NULL**

### Changelog
___

|Version|Description|
|---|---|
|4.6.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)