
# \Faker\ORM\Propel2\EntityPopulator
___
Service class for populating a table through a Propel ActiveRecord class.


## Synopsis
___

```php
namespace Faker\ORM\Propel2;

class EntityPopulator {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public __construct ( string $class ) { }
  public execute ( $con, $insertedEntities ) { }
  public getClass (  ) : string { }
  public getColumnFormatters (  ) : array { }
  public getModifiers (  ) : array { }
  public guessColumnFormatters ( \Faker\Generator $generator ) : array { }
  public guessModifiers ( \Faker\Generator $generator ) : array { }
  public mergeColumnFormattersWith ( $columnFormatters ) { }
  public mergeModifiersWith ( $modifiers ) { }
  public setColumnFormatters ( $columnFormatters ) { }
  public setModifiers ( $modifiers ) { }

}  
```



## Table of Contents
___
### Methods
___
* [__construct](Faker_ORM_Propel2_EntityPopulator~__construct) - Class constructor.
* [execute](Faker_ORM_Propel2_EntityPopulator~execute) - Insert one new record using the Entity class.
* [getClass](Faker_ORM_Propel2_EntityPopulator~getClass)
* [getColumnFormatters](Faker_ORM_Propel2_EntityPopulator~getColumnFormatters)
* [getModifiers](Faker_ORM_Propel2_EntityPopulator~getModifiers)
* [guessColumnFormatters](Faker_ORM_Propel2_EntityPopulator~guessColumnFormatters)
* [guessModifiers](Faker_ORM_Propel2_EntityPopulator~guessModifiers)
* [mergeColumnFormattersWith](Faker_ORM_Propel2_EntityPopulator~mergeColumnFormattersWith)
* [mergeModifiersWith](Faker_ORM_Propel2_EntityPopulator~mergeModifiersWith)
* [setColumnFormatters](Faker_ORM_Propel2_EntityPopulator~setColumnFormatters)
* [setModifiers](Faker_ORM_Propel2_EntityPopulator~setModifiers)



___

[Go back to Table of Contents](Home)