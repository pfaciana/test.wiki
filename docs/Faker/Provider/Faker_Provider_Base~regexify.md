
# \Faker\Provider\Base::regexify
___
Transforms a basic regular expression into a random string satisfying the expression.

### Description
___

```php
public regexify ( string $regex = '' ) : string
```

### Parameters
___
#### regex
> **Optional.** *(string)* A regular expression (delimiters are optional)  **Default: ''**

### Returns
___
*(string)*

### Examples
___
#### Example #1
```php
$faker->regexify('[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,4}'); // sm0@y8k96a.ej<br><br>Regex delimiters '/.../' and begin/end markers '^...$' are ignored.<br><br>Only supports a small subset of the regex syntax. For instance,<br>unicode, negated classes, unbounded ranges, subpatterns, back references,<br>assertions, recursive patterns, and comments are not supported. Escaping<br>support is extremely fragile.<br><br>This method is also VERY slow. Use it only when no other formatter<br>can generate the fake data you want. For instance, prefer calling<br>`$faker->email` rather than `regexify` with the previous regular<br>expression.<br><br>Also note than `bothify` can probably do most of what this method does,<br>but much faster. For instance, for a dummy email generation, try<br>`$faker->bothify('?????????@???.???')`.
```


### See Also
___
* [for a more robust implementation](https://github.com/icomefromthenet/ReverseRegex)



___

[Go back to \Faker\Provider\Base](Faker_Provider_Base)