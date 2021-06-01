
# \Faker\Provider\Biased::biasedNumberBetween
___
Returns a biased integer between $min and $max (both inclusive). The distribution depends on $function.

### Description
___

```php
public biasedNumberBetween ( integer $min = 0, integer $max = 100, callable $function = 'sqrt' ) : integer
```

The algorithm creates two doubles, x ∈ [0, 1], y ∈ [0, 1) and checks whether the return value of $function for x is greater than or equal to y. If this is the case the number is accepted and x is mapped to the appropriate integer between $min and $max. Otherwise two new doubles are created until the pair is accepted.

### Parameters
___
#### min
> **Optional.** *(integer)* Minimum value of the generated integers.  **Default: 0**
#### max
> **Optional.** *(integer)* Maximum value of the generated integers.  **Default: 100**
#### function
> **Optional.** *(callable)* A function mapping x ∈ [0, 1] onto a double ∈ [0, 1]  **Default: 'sqrt'**

### Returns
___
*(integer)* An integer between $min and $max.


___

[Go back to \Faker\Provider\Biased](Faker_Provider_Biased)