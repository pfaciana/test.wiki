
# \Faker\Provider\Base::randomElements
___
Returns randomly ordered subsequence of $count elements from a provided array

### Description
___

```php
public randomElements ( array $array = ['a', 'b', 'c',], integer $count = 1, boolean $allowDuplicates = FALSE ) : array
```

### Parameters
___
#### array
> **Optional.** *(array)* Array to take elements from.  **Default: 'a-c'**
#### count
> **Optional.** *(integer)* Number of elements to take.  **Default: 1**
#### allowDuplicates
> **Optional.** *(boolean)* Allow elements to be picked several times.  **Default: FALSE**

### Returns
___
*(array)* New array with $count elements from $array

### Throws
___
<dl>
<dt>\LengthException</dt><dd>When requesting more elements than provided</dd>
</dl>



___

[Go back to \Faker\Provider\Base](Faker_Provider_Base)