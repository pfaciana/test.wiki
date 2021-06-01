
# \Faker\Provider\Base::optional
___
Chainable method for making any formatter optional.

### Description
___

```php
public optional ( float|integer $weight = 0.5, $default = NULL ) : mixed|null
```

### Parameters
___
#### weight
> **Optional.** *(float|integer)* Set the probability of receiving a null value. "0" will always return null, "1" will always return the generator. If $weight is an integer value, then the same system works between 0 (always get false) and 100 (always get true).  **Default: 0.5**
#### default
> **Required.**

### Returns
___
*(mixed|null)*


___

[Go back to \Faker\Provider\Base](Faker_Provider_Base)