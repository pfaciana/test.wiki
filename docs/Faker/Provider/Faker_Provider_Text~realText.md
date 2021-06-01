
# \Faker\Provider\Text::realText
___
Generate a text string by the Markov chain algorithm.

### Description
___

```php
public realText ( integer $maxNbChars = 200, integer $indexSize = 2 ) : string
```

Depending on the $maxNbChars, returns a random valid looking text. The algorithm generates a weighted table with the specified number of words as the index and the possible following words as the value.

### Parameters
___
#### maxNbChars
> **Optional.** *(integer)* Maximum number of characters the text should contain (minimum: 10)  **Default: 200**
#### indexSize
> **Optional.** *(integer)* Determines how many words are considered for the generation of the next word. The minimum is 1, and it produces a higher level of randomness, although the generated text usually doesn't make sense. Higher index sizes (up to 5) produce more correct text, at the price of less randomness.  **Default: 2**

### Returns
___
*(string)*

### Examples
___
#### Example #1
```php
'Alice, swallowing down her flamingo, and began by taking the little golden key'
```



___

[Go back to \Faker\Provider\Text](Faker_Provider_Text)