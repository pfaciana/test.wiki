
# \Faker\ORM\Mandango\EntityPopulator
___
Service class for populating a table through a Mandango ActiveRecord class.


## Synopsis
___

```php
namespace Faker\ORM\Mandango;

class EntityPopulator {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public __construct ( string $class ) { }
  public execute ( Mandango $mandango, $insertedEntities ) { }
  public getClass (  ) : string { }
  public getColumnFormatters (  ) : array { }
  public guessColumnFormatters ( \Faker\Generator $generator, Mandango $mandango ) : array { }
  public mergeColumnFormattersWith ( $columnFormatters ) { }
  public setColumnFormatters ( $columnFormatters ) { }

}  
```



## Table of Contents
___
### Methods
___
* [__construct](Faker_ORM_Mandango_EntityPopulator~__construct) - Class constructor.
* [execute](Faker_ORM_Mandango_EntityPopulator~execute) - Insert one new record using the Entity class.
* [getClass](Faker_ORM_Mandango_EntityPopulator~getClass)
* [getColumnFormatters](Faker_ORM_Mandango_EntityPopulator~getColumnFormatters)
* [guessColumnFormatters](Faker_ORM_Mandango_EntityPopulator~guessColumnFormatters)
* [mergeColumnFormattersWith](Faker_ORM_Mandango_EntityPopulator~mergeColumnFormattersWith)
* [setColumnFormatters](Faker_ORM_Mandango_EntityPopulator~setColumnFormatters)



___

[Go back to Table of Contents](Home)