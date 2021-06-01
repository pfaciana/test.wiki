
# do_feed
___
Load the feed template from the use of an action hook.

### Description
___

```php
do_feed (  )
```

If the feed action does not have a hook, then the function will die with a message telling the visitor that the feed is not valid.

It is better to only have one hook for each feed.

### Globals
___
#### $wp_query
> *(WP_Query)* Used to tell if the use a comment feed.


### Changelog
___

|Version|Description|
|---|---|
|2.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)