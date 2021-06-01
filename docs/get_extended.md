
# get_extended
___
Get extended entry info (<!--more-->).

### Description
___

```php
get_extended ( string $post ) : string[]
```

There should not be any space after the second dash and before the word 'more'. There can be text or space(s) after the word 'more', but won't be referenced.

The returned array has 'main', 'extended', and 'more_text' keys. Main has the text before the `<!--more-->`. The 'extended' key has the content after the `<!--more-->` comment. The 'more_text' key has the custom "Read More" text.

### Parameters
___
#### post
> **Required.** *(string)* Post content.

### Returns
___
*(string[])* Extended entry info.  **Default: ['main' => '', 'extended' => '', 'more_text' => '',]**
> 
> |Name|Type|Description|
> |---|---|---|
> |**main**|*(string)*|Content before the more tag.|
> |**extended**|*(string)*|Content after the more tag.|
> |**more_text**|*(string)*|Custom read more text, or empty string.|

### Changelog
___

|Version|Description|
|---|---|
|1.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)