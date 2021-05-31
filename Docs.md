```php
array_search  ( mixed $needle , array $haystack , bool $strict = false ) : int|string|false

<a href="">asfd</a>
```

**[text1](link1)**

[t**ex**t2](link2)

### Parameters
___
#### message
> **Optional.** *(string|WP_Error)* Error message. If this is a WP_Error object, and not an Ajax or XML-RPC request, the error's messages are used.  **Default: ""**
#### title
> **Optional.** *(string|int)* Error title. If `$message` is a `WP_Error` object, error data with the key 'title' may be used to specify the title. If `$title` is an integer, then it is treated as the response code.  **Default: ""**
#### args
> **Optional.** *(string|array|int)* Arguments to control behavior. If `$args` is an integer, then it is treated as the response code.  **Default: {"response":"200 for Ajax requests, 500 otherwise","link_url":"","link_text":"","back_link":false,"text_direction":"the value of is_rtl()","code":"'wp_die', or the main error code if $message\nis a WP_Error","exit":true}**
> 
> |Name|Type|Description|
> |---|---|---|
> |**response**|*(int)*|The HTTP response code. **Default: "200 for Ajax requests, 500 otherwise"**|
> |**link_url**|*(string)*|A URL to include a link to. Only works in combination with $link_text. **Default: ""**|
> |**link_text**|*(string)*|A label for the link to include. Only works in combination with $link_url. **Default: ""**|
> |**back_link**|*(bool)*|Whether to include a link to go back. **Default: false**|
> |**text_direction**|*(string)*|The text direction. This is only useful internally, when WordPress is still loading and the site's locale is not set up yet. Accepts 'rtl'. **Default: "the value of is_rtl()"**|
> |**code**|*(string)*|Error code to use. **Default: "'wp_die', or the main error code if $message is a WP_Error"**|
> |**exit**|*(bool)*|Whether to exit the process after completion. **Default: true**|
