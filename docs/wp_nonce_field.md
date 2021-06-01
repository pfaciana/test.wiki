
# wp_nonce_field
___
Retrieve or display nonce hidden field for forms.

### Description
___

```php
wp_nonce_field ( int|string $action = -1, string $name = '_wpnonce', bool $referer = TRUE, bool $echo = TRUE ) : string
```

The nonce field is used to validate that the contents of the form came from the location on the current site and not somewhere else. The nonce does not offer absolute protection, but should protect against most cases. It is very important to use nonce field in forms.

The $action and $name are optional, but if you want to have better security, it is strongly suggested to set those two parameters. It is easier to just call the function without any parameters, because validation of the nonce doesn't require any parameters, but since crackers know what the default is it won't be difficult for them to find a way around your nonce and cause damage.

The input name will be whatever $name value you gave. The input value will be the nonce creation value.

### Parameters
___
#### action
> **Optional.** *(int|string)* Action name.  **Default: -1**
#### name
> **Optional.** *(string)* Nonce name.  **Default: '_wpnonce'**
#### referer
> **Optional.** *(bool)* Whether to set the referer field for validation.  **Default: TRUE**
#### echo
> **Optional.** *(bool)* Whether to display or return hidden form field.  **Default: TRUE**

### Returns
___
*(string)* Nonce field HTML markup.

### Changelog
___

|Version|Description|
|---|---|
|2.0.4|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)