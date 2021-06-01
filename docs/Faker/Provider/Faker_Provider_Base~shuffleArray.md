
# \Faker\Provider\Base::shuffleArray
___
Returns a shuffled version of the array.

### Description
___

```php
public shuffleArray ( array $array = [] ) : array
```

This function does not mutate the original array. It uses the Fisher–Yates algorithm, which is unbiased, together with a Mersenne twister random generator. This function is therefore more random than PHP's shuffle() function, and it is seedable.

### Parameters
___
#### array
> **Optional.** *(array)* The set to shuffle  **Default: []**

### Returns
___
*(array)* The shuffled set

### Examples
___
#### Example #1
```php
$faker->shuffleArray([1, 2, 3]); // [2, 1, 3]
```


### See Also
___
* [http://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle](http://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle)



___

[Go back to \Faker\Provider\Base](Faker_Provider_Base)