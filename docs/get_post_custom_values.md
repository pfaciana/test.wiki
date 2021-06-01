
# get_post_custom_values
___
Retrieve values for a custom post field.

### Description
___

```php
get_post_custom_values ( string $key = '', int $post_id = 0 ) : array|null
```

The parameters must not be considered optional. All of the post meta fields will be retrieved and only the meta field key values returned.

### Parameters
___
#### key
> **Optional.** *(string)* Meta field key.  **Default: ''**
#### post_id
> **Optional.** *(int)* Post ID.  **Default: 'ID of the global $post'**

### Returns
___
*(array|null)* Meta field values.

### Changelog
___

|Version|Description|
|---|---|
|1.2.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)