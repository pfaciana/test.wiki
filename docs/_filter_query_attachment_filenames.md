
# _filter_query_attachment_filenames
___
Filters the SQL clauses of an attachment query to include filenames.

### Description
___

```php
_filter_query_attachment_filenames ( string[] $clauses ) : string[]
```

### Parameters
___
#### clauses
> **Required.** *(string[])* An array including WHERE, GROUP BY, JOIN, ORDER BY, DISTINCT, fields (SELECT), and LIMITS clauses.

### Returns
___
*(string[])* The modified array of clauses.

### Globals
___
#### $wpdb
> *(wpdb)* WordPress database abstraction object.


### Changelog
___

|Version|Description|
|---|---|
|4.7.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)