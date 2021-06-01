
# wp_get_upload_dir
___
Retrieves uploads directory information.

### Description
___

```php
wp_get_upload_dir (  ) : array
```

Same as wp_upload_dir() but "light weight" as it doesn't attempt to create the uploads directory. Intended for use in themes, when only 'basedir' and 'baseurl' are needed, generally in all cases when not uploading files.

### Returns
___
*(array)* See wp_upload_dir() for description.

### See Also
___
* [wp_upload_dir](wp_upload_dir)


### Changelog
___

|Version|Description|
|---|---|
|4.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)