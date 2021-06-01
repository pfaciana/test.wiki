
# wc_locate_template
___
Locate a template and return the path for inclusion.

### Description
___

```php
wc_locate_template ( string $template_name, string $template_path = '', string $default_path = '' ) : string
```

This is the load order:

yourtheme/$template_path/$template_name yourtheme/$template_name $default_path/$template_name

### Parameters
___
#### template_name
> **Required.** *(string)* Template name.
#### template_path
> **Optional.** *(string)* Template path.  **Default: ''**
#### default_path
> **Optional.** *(string)* (default: '').  **Default: 'path'**

### Returns
___
*(string)*


___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)