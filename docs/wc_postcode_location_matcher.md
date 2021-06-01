
# wc_postcode_location_matcher
___
Used by shipping zones and taxes to compare a given $postcode to stored postcodes to find matches for numerical ranges, and wildcards.

### Description
___

```php
wc_postcode_location_matcher ( string $postcode, array $objects, string $object_id_key, string $object_compare_key, string $country = '' ) : array
```

### Parameters
___
#### postcode
> **Required.** *(string)* Postcode you want to match against stored postcodes.
#### objects
> **Required.** *(array)* Array of postcode objects from Database.
#### object_id_key
> **Required.** *(string)* DB column name for the ID.
#### object_compare_key
> **Required.** *(string)* DB column name for the value.
#### country
> **Optional.** *(string)* Country from which this postcode belongs. Allows for formatting.  **Default: ''**

### Returns
___
*(array)* Array of matching object ID and matching values.

### Changelog
___

|Version|Description|
|---|---|
|2.6.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)