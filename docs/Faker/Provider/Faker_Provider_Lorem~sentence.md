
# \Faker\Provider\Lorem::sentence
___
Generate a random sentence

### Description
___

```php
public sentence ( integer $nbWords = 6, boolean $variableNbWords = TRUE ) : string
```

### Parameters
___
#### nbWords
> **Optional.** *(integer)* around how many words the sentence should contain  **Default: 6**
#### variableNbWords
> **Optional.** *(boolean)* set to false if you want exactly $nbWords returned, otherwise $nbWords may vary by +/-40% with a minimum of 1  **Default: TRUE**

### Returns
___
*(string)*

### Examples
___
#### Example #1
```php
'Lorem ipsum dolor sit amet.'
```



___

[Go back to \Faker\Provider\Lorem](Faker_Provider_Lorem)