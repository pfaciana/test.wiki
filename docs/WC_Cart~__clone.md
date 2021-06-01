
# WC_Cart::__clone
___
When cloning, ensure object properties are handled.

### Description
___

```php
public WC_Cart,__clone (  )
```

These properties store a reference to the cart, so we use new instead of clone.