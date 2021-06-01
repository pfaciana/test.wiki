
# wc_send_frame_options_header
___
When loading sensitive checkout or account pages, send a HTTP header to limit rendering of pages to same origin iframes for security reasons.

### Description
___

```php
wc_send_frame_options_header (  )
```

Can be disabled with: remove_action( 'template_redirect', 'wc_send_frame_options_header' );

### Changelog
___

|Version|Description|
|---|---|
|2.3.10|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)