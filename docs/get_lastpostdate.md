
# get_lastpostdate
___
Retrieves the most recent time that a post on the site was published.

### Description
___

```php
get_lastpostdate ( string $timezone = 'server', string $post_type = 'any' ) : string
```

The server timezone is the default and is the difference between GMT and server time. The 'blog' value is the date when the last post was posted. The 'gmt' is when the last post was posted in GMT formatted date.

### Parameters
___
#### timezone
> **Optional.** *(string)* The timezone for the timestamp. Accepts 'server', 'blog', or 'gmt'. 'server' uses the server's internal timezone. 'blog' uses the `post_date` field, which proxies to the timezone set for the site. 'gmt' uses the `post_date_gmt` field.  **Default: 'server'**
#### post_type
> **Optional.** *(string)* The post type to check.  **Default: 'any'**

### Returns
___
*(string)* The date of the last post, or false on failure.

### Changelog
___

|Version|Description|
|---|---|
|4.4.0|The `$post_type` argument was added.|
|0.71|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)