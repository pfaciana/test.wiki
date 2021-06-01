
# \Faker\Provider\Base::shuffleString
___
Returns a shuffled version of the string.

### Description
___

```php
public shuffleString ( string $string = '', string $encoding = 'UTF-8' ) : string
```

This function does not mutate the original string. It uses the Fisher–Yates algorithm, which is unbiased, together with a Mersenne twister random generator. This function is therefore more random than PHP's shuffle() function, and it is seedable. Additionally, it is UTF8 safe if the mb extension is available.

### Parameters
___
#### string
> **Optional.** *(string)* The set to shuffle  **Default: ''**
#### encoding
> **Optional.** *(string)* The string encoding  **Default: 'to UTF-8'**

### Returns
___
*(string)* The shuffled set

### Examples
___
#### Example #1
```php
$faker->shuffleString('hello, world'); // 'rlo,h eold!lw'
```


### See Also
___
* [http://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle](http://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle)



___

[Go back to \Faker\Provider\Base](Faker_Provider_Base)