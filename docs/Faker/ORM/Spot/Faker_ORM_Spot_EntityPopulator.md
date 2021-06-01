
# \Faker\ORM\Spot\EntityPopulator
___
Service class for populating a table through a Spot Entity class.


## Synopsis
___

```php
namespace Faker\ORM\Spot;

class EntityPopulator {

  /* Public Constants */
  public RELATED_FETCH_COUNT = 10;

  /* No Public Properties */

  /* Public Methods */
  public __construct ( Mapper $mapper, Locator $locator, $useExistingData = FALSE ) { }
  public execute ( $insertedEntities ) : string { }
  public getColumnFormatters (  ) : array { }
  public getMapper (  ) : string { }
  public getModifiers (  ) : array { }
  public guessColumnFormatters ( Generator $generator ) : array { }
  public mergeColumnFormattersWith ( $columnFormatters ) { }
  public mergeModifiersWith ( array $modifiers ) { }
  public setColumnFormatters ( $columnFormatters ) { }
  public setModifiers ( array $modifiers ) { }

}  
```



## Table of Contents
___
### Constants
___
* [RELATED_FETCH_COUNT](Faker_ORM_Spot_EntityPopulator~RELATED_FETCH_COUNT) - When fetching existing data - fetch only few first rows.

### Methods
___
* [__construct](Faker_ORM_Spot_EntityPopulator~__construct) - Class constructor.
* [execute](Faker_ORM_Spot_EntityPopulator~execute) - Insert one new record using the Entity class.
* [getColumnFormatters](Faker_ORM_Spot_EntityPopulator~getColumnFormatters)
* [getMapper](Faker_ORM_Spot_EntityPopulator~getMapper)
* [getModifiers](Faker_ORM_Spot_EntityPopulator~getModifiers)
* [guessColumnFormatters](Faker_ORM_Spot_EntityPopulator~guessColumnFormatters)
* [mergeColumnFormattersWith](Faker_ORM_Spot_EntityPopulator~mergeColumnFormattersWith)
* [mergeModifiersWith](Faker_ORM_Spot_EntityPopulator~mergeModifiersWith)
* [setColumnFormatters](Faker_ORM_Spot_EntityPopulator~setColumnFormatters)
* [setModifiers](Faker_ORM_Spot_EntityPopulator~setModifiers)



___

[Go back to Table of Contents](Home)