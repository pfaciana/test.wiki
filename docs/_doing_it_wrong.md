
# _doing_it_wrong
___
Mark something as being incorrectly called.

### Description
___

```php
_doing_it_wrong ( string $function, string $message, string $version )
```

There is a hook {@see 'doing_it_wrong_run'} that will be called that can be used to get the backtrace up to what file and function called the deprecated function.

The current behavior is to trigger a user error if `WP_DEBUG` is true.

### Parameters
___
#### function
> **Required.** *(string)* The function that was called.
#### message
> **Required.** *(string)* A message explaining what has been done incorrectly.
#### version
> **Required.** *(string)* The version of WordPress where the message was added.

### Changelog
___

|Version|Description|
|---|---|
|3.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)