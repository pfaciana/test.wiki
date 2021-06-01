
# \Faker\Provider\Base::shuffle
___
Returns a shuffled version of the argument.

### Description
___

```php
public shuffle ( array|string $arg = '' ) : array|string
```

This function accepts either an array, or a string.

### Parameters
___
#### arg
> **Optional.** *(array|string)* The set to shuffle  **Default: ''**

### Returns
___
*(array|string)* The shuffled set

### Examples
___
#### Example #1
```php
$faker->shuffle([1, 2, 3]); // [2, 1, 3]
```
#### Example #2
```php
$faker->shuffle('hello, world'); // 'rlo,h eold!lw'
```


### See Also
___
* shuffleArray
* shuffleString



___

[Go back to \Faker\Provider\Base](Faker_Provider_Base)