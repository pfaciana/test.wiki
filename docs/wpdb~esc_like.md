
# wpdb::esc_like
___
First half of escaping for LIKE special characters % and _ before preparing for MySQL.

### Description
___

```php
public wpdb,esc_like ( $text, string $undefined ) : string
```

Use this only before wpdb::prepare() or esc_sql().  Reversing the order is very bad for security.

Example Prepared Statement:

$wild = '%'; $find = 'only 43% of planets'; $like = $wild . $wpdb->esc_like( $find ) . $wild; $sql  = $wpdb->prepare( "SELECT * FROM $wpdb->posts WHERE post_content LIKE %s", $like );

Example Escape Chain:

$sql  = esc_sql( $wpdb->esc_like( $input ) );

### Parameters
___
#### text
> **Required.**
#### undefined
> **Required.** *(string)* The raw text to be escaped. The input typed by the user should have no extra or deleted slashes.

### Returns
___
*(string)* Text in the form of a LIKE phrase. The output is not SQL safe. Call $wpdb::prepare() or real_escape next.

### Changelog
___

|Version|Description|
|---|---|
|4.0.0|@since|
