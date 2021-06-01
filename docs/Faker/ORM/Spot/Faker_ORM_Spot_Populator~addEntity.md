
# \Faker\ORM\Spot\Populator::addEntity
___
Add an order for the generation of $number records for $entity.

### Description
___

```php
public addEntity ( string $entityName, int $number, array $customColumnFormatters = [], array $customModifiers = [], bool $useExistingData = FALSE )
```

### Parameters
___
#### entityName
> **Required.** *(string)* Name of Entity object to generate
#### number
> **Required.** *(int)* The number of entities to populate
#### customColumnFormatters
> **Optional.** *(array)*  **Default: []**
#### customModifiers
> **Optional.** *(array)*  **Default: []**
#### useExistingData
> **Optional.** *(bool)* Should we use existing rows (e.g. roles) to populate relations?  **Default: FALSE**


___

[Go back to \Faker\ORM\Spot\Populator](Faker_ORM_Spot_Populator)