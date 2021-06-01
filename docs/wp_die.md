
# wp_die
___
Kill WordPress execution and display HTML message with error message.

### Description
___

```php
wp_die ( string|WP_Error $message = '', string|int $title = '', string|array|int $args = [] )
```

This function complements the `die()` PHP function. The difference is that HTML will be displayed to the user. It is recommended to use this function only when the execution should not continue any further. It is not recommended to call this function very often, and try to handle as many errors as possible silently or more gracefully.

As a shorthand, the desired HTTP response code may be passed as an integer to the `$title` parameter (the default title would apply) or the `$args` parameter.

### Parameters
___
#### message
> **Optional.** *(string|WP_Error)* Error message. If this is a WP_Error object, and not an Ajax or XML-RPC request, the error's messages are used.  **Default: ''**
#### title
> **Optional.** *(string|int)* Error title. If `$message` is a `WP_Error` object, error data with the key 'title' may be used to specify the title. If `$title` is an integer, then it is treated as the response code.  **Default: ''**
#### args
> **Optional.** *(string|array|int)* Arguments to control behavior. If `$args` is an integer, then it is treated as the response code.  **Default: ['response' => '200 for Ajax requests, 500 otherwise', 'link_url' => '', 'link_text' => '', 'back_link' => FALSE, 'text_direction' => 'the value of is_rtl()', 'code' => '"wp_die", or the main error code if $message\ is a WP_Error', 'exit' => TRUE,]**
> 
> |Name|Type|Description|
> |---|---|---|
> |**response**|*(int)*|The HTTP response code. **Default: '200 for Ajax requests, 500 otherwise'**|
> |**link_url**|*(string)*|A URL to include a link to. Only works in combination with $link_text. **Default: ''**|
> |**link_text**|*(string)*|A label for the link to include. Only works in combination with $link_url. **Default: ''**|
> |**back_link**|*(bool)*|Whether to include a link to go back. **Default: FALSE**|
> |**text_direction**|*(string)*|The text direction. This is only useful internally, when WordPress is still loading and the site's locale is not set up yet. Accepts 'rtl'. **Default: 'the value of is_rtl()'**|
> |**code**|*(string)*|Error code to use. **Default: '"wp_die", or the main error code if $message is a WP_Error'**|
> |**exit**|*(bool)*|Whether to exit the process after completion. **Default: TRUE**|

### Changelog
___

|Version|Description|
|---|---|
|5.1.0|The `$link_url`, `$link_text`, and `$exit` arguments were added.|
|4.1.0|The `$title` and `$args` parameters were changed to optionally accept an integer to be used as the response code.|
|2.0.4|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)