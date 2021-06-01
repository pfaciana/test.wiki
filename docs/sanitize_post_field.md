
# sanitize_post_field
___
Sanitizes a post field based on context.

### Description
___

```php
sanitize_post_field ( string $field, mixed $value, int $post_id, string $context = 'display' ) : mixed
```

Possible context values are:  'raw', 'edit', 'db', 'display', 'attribute' and 'js'. The 'display' context is used by default. 'attribute' and 'js' contexts are treated like 'display' when calling filters.

### Parameters
___
#### field
> **Required.** *(string)* The Post Object field name.
#### value
> **Required.** *(mixed)* The Post Object value.
#### post_id
> **Required.** *(int)* Post ID.
#### context
> **Optional.** *(string)* How to sanitize the field. Possible values are 'raw', 'edit', 'db', 'display', 'attribute' and 'js'.  **Default: 'display'**

### Returns
___
*(mixed)* Sanitized value.

### Changelog
___

|Version|Description|
|---|---|
|4.4.0|Like `sanitize_post()`, `$context` defaults to 'display'.|
|2.3.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)