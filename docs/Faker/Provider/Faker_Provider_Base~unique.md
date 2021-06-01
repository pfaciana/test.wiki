
# \Faker\Provider\Base::unique
___
Chainable method for making any formatter unique.

### Description
___

```php
public unique ( boolean $reset = FALSE, integer $maxRetries = 10000 ) : UniqueGenerator
```

<code> // will never return twice the same value $faker->unique()->randomElement(array(1, 2, 3)); </code>

### Parameters
___
#### reset
> **Optional.** *(boolean)* If set to true, resets the list of existing values  **Default: FALSE**
#### maxRetries
> **Optional.** *(integer)* Maximum number of retries to find a unique value, After which an OverflowException is thrown.  **Default: 10000**

### Returns
___
*(UniqueGenerator)* A proxy class returning only non-existing values

### Throws
___
<dl>
<dt>\OverflowException</dt><dd>When no unique value can be found by iterating $maxRetries times</dd>
</dl>



___

[Go back to \Faker\Provider\Base](Faker_Provider_Base)