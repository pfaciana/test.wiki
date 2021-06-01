
# wpdb::prepare
___
Prepares a SQL query for safe execution. Uses sprintf()-like syntax.

### Description
___

```php
public wpdb,prepare ( $query, $args, string $undefined, array|mixed $undefined, mixed $args,... ) : string|void
```

The following placeholders can be used in the query string: %d (integer) %f (float) %s (string)

All placeholders MUST be left unquoted in the query string. A corresponding argument MUST be passed for each placeholder.

For compatibility with old behavior, numbered or formatted string placeholders (eg, %1$s, %5s) will not have quotes added by this function, so should be passed with appropriate quotes around them for your usage.

Literal percentage signs (%) in the query string must be written as %%. Percentage wildcards (for example, to use in LIKE syntax) must be passed via a substitution argument containing the complete LIKE string, these cannot be inserted directly in the query string. Also see {@see wpdb::esc_like()}.

Arguments may be passed as individual arguments to the method, or as a single array containing all arguments. A combination of the two is not supported.

Examples: $wpdb->prepare( "SELECT * FROM `table` WHERE `column` = %s AND `field` = %d OR `other_field` LIKE %s", array( 'foo', 1337, '%bar' ) ); $wpdb->prepare( "SELECT DATE_FORMAT(`field`, '%%c') FROM `table` WHERE `column` = %s", 'foo' );

### Parameters
___
#### query
> **Required.**
#### args
> **Required.**
#### undefined
> **Required.** *(string)* Query statement with sprintf()-like placeholders
#### undefined
> **Required.** *(array|mixed)* The array of variables to substitute into the query's placeholders if being called with an array of arguments, or the first variable to substitute into the query's placeholders if being called with individual arguments.
#### args,...
> **Required.** *(mixed)* further variables to substitute into the query's placeholders if being called wih individual arguments.

### Returns
___
*(string|void)* Sanitized query string, if there is a query to prepare.

### See Also
___
* [Description of syntax.](https://secure.php.net/sprintf)


### Changelog
___

|Version|Description|
|---|---|
|2.3.0|@since|
