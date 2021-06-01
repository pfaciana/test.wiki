
# _xmlrpc_wp_die_handler
___
Kill WordPress execution and display XML message with error message.

### Description
___

```php
_xmlrpc_wp_die_handler ( string $message, string $title = '', string|array $args = [] )
```

This is the handler for wp_die when processing XMLRPC requests.

### Parameters
___
#### message
> **Required.** *(string)* Error message.
#### title
> **Optional.** *(string)* Error title.  **Default: ''**
#### args
> **Optional.** *(string|array)* Arguments to control behavior.  **Default: []**

### Globals
___
#### $wp_xmlrpc_server
> *(wp_xmlrpc_server)*


### Changelog
___

|Version|Description|
|---|---|
|3.2.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)