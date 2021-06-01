
# \Faker\ORM\Doctrine\EntityPopulator
___
Service class for populating a table through a Doctrine Entity class.


## Synopsis
___

```php
namespace Faker\ORM\Doctrine;

class EntityPopulator {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public __construct ( ClassMetadata $class ) { }
  public execute ( ObjectManager $manager, $insertedEntities, bool $generateId = FALSE ) : EntityPopulator { }
  public getClass (  ) : string { }
  public getColumnFormatters (  ) : array { }
  public getModifiers (  ) : array { }
  public guessColumnFormatters ( \Faker\Generator $generator ) : array { }
  public mergeColumnFormattersWith ( $columnFormatters ) { }
  public mergeModifiersWith ( array $modifiers ) { }
  public setColumnFormatters ( $columnFormatters ) { }
  public setModifiers ( array $modifiers ) { }

}  
```



## Table of Contents
___
### Methods
___
* [__construct](Faker_ORM_Doctrine_EntityPopulator~__construct) - Class constructor.
* [execute](Faker_ORM_Doctrine_EntityPopulator~execute) - Insert one new record using the Entity class.
* [getClass](Faker_ORM_Doctrine_EntityPopulator~getClass)
* [getColumnFormatters](Faker_ORM_Doctrine_EntityPopulator~getColumnFormatters)
* [getModifiers](Faker_ORM_Doctrine_EntityPopulator~getModifiers)
* [guessColumnFormatters](Faker_ORM_Doctrine_EntityPopulator~guessColumnFormatters)
* [mergeColumnFormattersWith](Faker_ORM_Doctrine_EntityPopulator~mergeColumnFormattersWith)
* [mergeModifiersWith](Faker_ORM_Doctrine_EntityPopulator~mergeModifiersWith)
* [setColumnFormatters](Faker_ORM_Doctrine_EntityPopulator~setColumnFormatters)
* [setModifiers](Faker_ORM_Doctrine_EntityPopulator~setModifiers)



___

[Go back to Table of Contents](Home)