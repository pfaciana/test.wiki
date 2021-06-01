
# \Faker\Provider\Base::valid
___
Chainable method for forcing any formatter to return only valid values.

### Description
___

```php
public valid ( Closure $validator = NULL, integer $maxRetries = 10000 ) : ValidGenerator
```

The value validity is determined by a function passed as first argument.

<code> $values = array(); $evenValidator = function ($digit) { return $digit % 2 === 0; }; for ($i=0; $i < 10; $i++) { $values []= $faker->valid($evenValidator)->randomDigit; } print_r($values); // [0, 4, 8, 4, 2, 6, 0, 8, 8, 6] </code>

### Parameters
___
#### validator
> **Required.** *(Closure)* A function returning true for valid values
#### maxRetries
> **Optional.** *(integer)* Maximum number of retries to find a unique value, After which an OverflowException is thrown.  **Default: 10000**

### Returns
___
*(ValidGenerator)* A proxy class returning only valid values

### Throws
___
<dl>
<dt>\OverflowException</dt><dd>When no valid value can be found by iterating $maxRetries times</dd>
</dl>



___

[Go back to \Faker\Provider\Base](Faker_Provider_Base)