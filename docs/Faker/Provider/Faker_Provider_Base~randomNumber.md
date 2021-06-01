
# \Faker\Provider\Base::randomNumber
___
Returns a random integer with 0 to $nbDigits digits.

### Description
___

```php
public randomNumber ( integer $nbDigits = NULL, boolean $strict = FALSE ) : integer
```

The maximum value returned is mt_getrandmax()

### Parameters
___
#### nbDigits
> **Required.** *(integer)* random number between 1 and 9  **Default: 'a'**
#### strict
> **Optional.** *(boolean)* Whether the returned number should have exactly $nbDigits  **Default: FALSE**

### Returns
___
*(integer)*

### Examples
___
#### Example #1
```php
79907610
```



___

[Go back to \Faker\Provider\Base](Faker_Provider_Base)