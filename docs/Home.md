## Table of Contents

### global

### Faker\Calculator

* Classes
  * [Ean](Faker_Calculator_Ean) - Utility class for validating EAN-8 and EAN-13 numbers
  * [Iban](Faker_Calculator_Iban)
  * [Inn](Faker_Calculator_Inn)
  * [Luhn](Faker_Calculator_Luhn) - Utility class for generating and validating Luhn numbers.
  * [TCNo](Faker_Calculator_TCNo)

### Faker

* Classes
  * [DefaultGenerator](Faker_DefaultGenerator) - This generator returns a default value for all called properties and methods. It works with Faker\Generator\Base-).
  * [Documentor](Faker_Documentor)
  * [Factory](Faker_Factory)
  * [Generator](Faker_Generator)
  * [UniqueGenerator](Faker_UniqueGenerator) - Proxy for other generators, to return only unique values. Works with Faker\Generator\Base->unique()
  * [ValidGenerator](Faker_ValidGenerator) - Proxy for other generators, to return only valid values. Works with Faker\Generator\Base->valid()

### Faker\Guesser

* Classes
  * [Name](Faker_Guesser_Name)

### Faker\ORM\CakePHP

* Classes
  * [ColumnTypeGuesser](Faker_ORM_CakePHP_ColumnTypeGuesser)
  * [EntityPopulator](Faker_ORM_CakePHP_EntityPopulator)
  * [Populator](Faker_ORM_CakePHP_Populator)

### Faker\ORM\Doctrine

* Classes
  * [ColumnTypeGuesser](Faker_ORM_Doctrine_ColumnTypeGuesser)
  * [EntityPopulator](Faker_ORM_Doctrine_EntityPopulator) - Service class for populating a table through a Doctrine Entity class.
  * [Populator](Faker_ORM_Doctrine_Populator) - Service class for populating a database using the Doctrine ORM or ODM. A Populator can populate several tables using ActiveRecord classes.

### Faker\ORM\Mandango

* Classes
  * [ColumnTypeGuesser](Faker_ORM_Mandango_ColumnTypeGuesser)
  * [EntityPopulator](Faker_ORM_Mandango_EntityPopulator) - Service class for populating a table through a Mandango ActiveRecord class.
  * [Populator](Faker_ORM_Mandango_Populator) - Service class for populating a database using Mandango. A Populator can populate several tables using ActiveRecord classes.

### Faker\ORM\Propel

* Classes
  * [ColumnTypeGuesser](Faker_ORM_Propel_ColumnTypeGuesser)
  * [EntityPopulator](Faker_ORM_Propel_EntityPopulator) - Service class for populating a table through a Propel ActiveRecord class.
  * [Populator](Faker_ORM_Propel_Populator) - Service class for populating a database using the Propel ORM. A Populator can populate several tables using ActiveRecord classes.

### Faker\ORM\Propel2

* Classes
  * [ColumnTypeGuesser](Faker_ORM_Propel2_ColumnTypeGuesser)
  * [EntityPopulator](Faker_ORM_Propel2_EntityPopulator) - Service class for populating a table through a Propel ActiveRecord class.
  * [Populator](Faker_ORM_Propel2_Populator) - Service class for populating a database using the Propel ORM. A Populator can populate several tables using ActiveRecord classes.

### Faker\ORM\Spot

* Classes
  * [ColumnTypeGuesser](Faker_ORM_Spot_ColumnTypeGuesser)
  * [EntityPopulator](Faker_ORM_Spot_EntityPopulator) - Service class for populating a table through a Spot Entity class.
  * [Populator](Faker_ORM_Spot_Populator) - Service class for populating a database using the Spot ORM.

### Faker\Provider

* Classes
  * [Address](Faker_Provider_Address) - extends Base.
  * [Barcode](Faker_Provider_Barcode) - extends Base.
  * [Base](Faker_Provider_Base)
  * [Biased](Faker_Provider_Biased) - extends Base.
  * [Color](Faker_Provider_Color) - extends Base.
  * [Company](Faker_Provider_Company) - extends Base.
  * [DateTime](Faker_Provider_DateTime) - extends Base.
  * [File](Faker_Provider_File) - extends Base.
  * [HtmlLorem](Faker_Provider_HtmlLorem) - extends Base.
  * [Image](Faker_Provider_Image) - Depends on image generation from http://lorempixel.com
  * [Internet](Faker_Provider_Internet) - extends Base.
  * [Lorem](Faker_Provider_Lorem) - extends Base.
  * [Miscellaneous](Faker_Provider_Miscellaneous) - extends Base.
  * [Payment](Faker_Provider_Payment) - extends Base.
  * [Person](Faker_Provider_Person) - extends Base.
  * [PhoneNumber](Faker_Provider_PhoneNumber) - extends Base.
  * [Text](Faker_Provider_Text) - extends Base.
  * [UserAgent](Faker_Provider_UserAgent) - extends Base.
  * [Uuid](Faker_Provider_Uuid) - extends Base.

### Faker\Provider\ar_JO

* Classes
  * [Address](Faker_Provider_ar_JO_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_ar_JO_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_ar_JO_Internet) - extends \Faker\Provider\Internet.
  * [Person](Faker_Provider_ar_JO_Person) - extends \Faker\Provider\Person.
  * [Text](Faker_Provider_ar_JO_Text) - extends \Faker\Provider\Text.

### Faker\Provider\ar_SA

* Classes
  * [Address](Faker_Provider_ar_SA_Address) - extends \Faker\Provider\Address.
  * [Color](Faker_Provider_ar_SA_Color) - extends \Faker\Provider\Color.
  * [Company](Faker_Provider_ar_SA_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_ar_SA_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_ar_SA_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_ar_SA_Person) - extends \Faker\Provider\Person.
  * [Text](Faker_Provider_ar_SA_Text) - extends \Faker\Provider\Text.

### Faker\Provider\at_AT

* Classes
  * [Payment](Faker_Provider_at_AT_Payment) - Class Payment

### Faker\Provider\bg_BG

* Classes
  * [Internet](Faker_Provider_bg_BG_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_bg_BG_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_bg_BG_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_bg_BG_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\bn_BD

* Classes
  * [Address](Faker_Provider_bn_BD_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_bn_BD_Company) - extends \Faker\Provider\Company.
  * [Person](Faker_Provider_bn_BD_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_bn_BD_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Utils](Faker_Provider_bn_BD_Utils)

### Faker\Provider\cs_CZ

* Classes
  * [Address](Faker_Provider_cs_CZ_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_cs_CZ_Company) - extends \Faker\Provider\Company.
  * [DateTime](Faker_Provider_cs_CZ_DateTime) - Czech months and days without setting locale
  * [Internet](Faker_Provider_cs_CZ_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_cs_CZ_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_cs_CZ_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_cs_CZ_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_cs_CZ_Text) - extends \Faker\Provider\Text.

### Faker\Provider\da_DK

* Classes
  * [Address](Faker_Provider_da_DK_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_da_DK_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_da_DK_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_da_DK_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_da_DK_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_da_DK_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\de_AT

* Classes
  * [Address](Faker_Provider_de_AT_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_de_AT_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_de_AT_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_de_AT_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_de_AT_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_de_AT_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_de_AT_Text) - extends \Faker\Provider\de_DE\Text.

### Faker\Provider\de_CH

* Classes
  * [Address](Faker_Provider_de_CH_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_de_CH_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_de_CH_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_de_CH_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_de_CH_Person) - extends \Faker\Provider\de_DE\Person.
  * [PhoneNumber](Faker_Provider_de_CH_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_de_CH_Text) - extends \Faker\Provider\Text.

### Faker\Provider\de_DE

* Classes
  * [Address](Faker_Provider_de_DE_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_de_DE_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_de_DE_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_de_DE_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_de_DE_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_de_DE_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_de_DE_Text) - extends \Faker\Provider\Text.

### Faker\Provider\el_CY

* Classes
  * [Address](Faker_Provider_el_CY_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_el_CY_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_el_CY_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_el_CY_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_el_CY_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_el_CY_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\el_GR

* Classes
  * [Address](Faker_Provider_el_GR_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_el_GR_Company) - extends \Faker\Provider\Company.
  * [Payment](Faker_Provider_el_GR_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_el_GR_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_el_GR_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_el_GR_Text) - extends \Faker\Provider\Text.

### Faker\Provider\en_AU

* Classes
  * [Address](Faker_Provider_en_AU_Address) - Class Address
  * [Internet](Faker_Provider_en_AU_Internet) - extends \Faker\Provider\Internet.
  * [PhoneNumber](Faker_Provider_en_AU_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\en_CA

* Classes
  * [Address](Faker_Provider_en_CA_Address) - Extend US class since most fields share the same format
  * [PhoneNumber](Faker_Provider_en_CA_PhoneNumber) - extends \Faker\Provider\en_US\PhoneNumber.

### Faker\Provider\en_GB

* Classes
  * [Address](Faker_Provider_en_GB_Address) - extends \Faker\Provider\Address.
  * [Internet](Faker_Provider_en_GB_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_en_GB_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_en_GB_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_en_GB_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\en_HK

* Classes
  * [Address](Faker_Provider_en_HK_Address) - extends \Faker\Provider\Address.
  * [Internet](Faker_Provider_en_HK_Internet) - extends \Faker\Provider\Internet.
  * [PhoneNumber](Faker_Provider_en_HK_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\en_IN

* Classes
  * [Address](Faker_Provider_en_IN_Address) - extends \Faker\Provider\Address.
  * [Internet](Faker_Provider_en_IN_Internet) - extends \Faker\Provider\Internet.
  * [Person](Faker_Provider_en_IN_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_en_IN_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\en_NG

* Classes
  * [Address](Faker_Provider_en_NG_Address) - extends \Faker\Provider\Address.
  * [Internet](Faker_Provider_en_NG_Internet) - extends \Faker\Provider\Internet.
  * [Person](Faker_Provider_en_NG_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_en_NG_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\en_NZ

* Classes
  * [Address](Faker_Provider_en_NZ_Address) - extends \Faker\Provider\en_US\Address.
  * [Internet](Faker_Provider_en_NZ_Internet) - extends \Faker\Provider\Internet.
  * [PhoneNumber](Faker_Provider_en_NZ_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\en_PH

* Classes
  * [Address](Faker_Provider_en_PH_Address) - extends \Faker\Provider\en_US\Address.
  * [PhoneNumber](Faker_Provider_en_PH_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\en_SG

* Classes
  * [Address](Faker_Provider_en_SG_Address) - extends \Faker\Provider\Address.
  * [PhoneNumber](Faker_Provider_en_SG_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\en_UG

* Classes
  * [Address](Faker_Provider_en_UG_Address) - extends \Faker\Provider\en_US\Address.
  * [Internet](Faker_Provider_en_UG_Internet) - extends \Faker\Provider\Internet.
  * [Person](Faker_Provider_en_UG_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_en_UG_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\en_US

* Classes
  * [Address](Faker_Provider_en_US_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_en_US_Company) - extends \Faker\Provider\Company.
  * [Payment](Faker_Provider_en_US_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_en_US_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_en_US_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_en_US_Text) - extends \Faker\Provider\Text.

### Faker\Provider\en_ZA

* Classes
  * [Address](Faker_Provider_en_ZA_Address) - extends \Faker\Provider\en_US\Address.
  * [Company](Faker_Provider_en_ZA_Company) - Class Company.
  * [Internet](Faker_Provider_en_ZA_Internet) - extends \Faker\Provider\Internet.
  * [Person](Faker_Provider_en_ZA_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_en_ZA_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\es_AR

* Classes
  * [Address](Faker_Provider_es_AR_Address) - extends \Faker\Provider\es_ES\Address.
  * [Company](Faker_Provider_es_AR_Company) - extends \Faker\Provider\Company.
  * [Person](Faker_Provider_es_AR_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_es_AR_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\es_ES

* Classes
  * [Address](Faker_Provider_es_ES_Address) - extends \Faker\Provider\Address.
  * [Color](Faker_Provider_es_ES_Color) - extends \Faker\Provider\Color.
  * [Company](Faker_Provider_es_ES_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_es_ES_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_es_ES_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_es_ES_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_es_ES_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_es_ES_Text) - extends \Faker\Provider\Text.

### Faker\Provider\es_PE

* Classes
  * [Address](Faker_Provider_es_PE_Address) - extends \Faker\Provider\es_ES\Address.
  * [Company](Faker_Provider_es_PE_Company) - extends \Faker\Provider\Company.
  * [Person](Faker_Provider_es_PE_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_es_PE_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\es_VE

* Classes
  * [Address](Faker_Provider_es_VE_Address) - extends \Faker\Provider\es_ES\Address.
  * [Company](Faker_Provider_es_VE_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_es_VE_Internet) - extends \Faker\Provider\Internet.
  * [Person](Faker_Provider_es_VE_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_es_VE_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\et_EE

* Classes
  * [Person](Faker_Provider_et_EE_Person) - Class Person

### Faker\Provider\fa_IR

* Classes
  * [Address](Faker_Provider_fa_IR_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_fa_IR_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_fa_IR_Internet) - extends \Faker\Provider\Internet.
  * [Person](Faker_Provider_fa_IR_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_fa_IR_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_fa_IR_Text) - extends \Faker\Provider\Text.

### Faker\Provider\fi_FI

* Classes
  * [Address](Faker_Provider_fi_FI_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_fi_FI_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_fi_FI_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_fi_FI_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_fi_FI_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_fi_FI_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\fr_BE

* Classes
  * [Address](Faker_Provider_fr_BE_Address) - extends \Faker\Provider\fr_FR\Address.
  * [Company](Faker_Provider_fr_BE_Company) - extends \Faker\Provider\fr_FR\Company.
  * [Internet](Faker_Provider_fr_BE_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_fr_BE_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_fr_BE_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_fr_BE_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\fr_CA

* Classes
  * [Address](Faker_Provider_fr_CA_Address) - extends \Faker\Provider\fr_FR\Address.
  * [Company](Faker_Provider_fr_CA_Company) - extends \Faker\Provider\fr_FR\Company.
  * [Person](Faker_Provider_fr_CA_Person) - extends \Faker\Provider\Person.
  * [Text](Faker_Provider_fr_CA_Text) - extends \Faker\Provider\Text.

### Faker\Provider\fr_CH

* Classes
  * [Address](Faker_Provider_fr_CH_Address) - extends \Faker\Provider\fr_FR\Address.
  * [Company](Faker_Provider_fr_CH_Company) - extends \Faker\Provider\fr_FR\Company.
  * [Internet](Faker_Provider_fr_CH_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_fr_CH_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_fr_CH_Person) - extends \Faker\Provider\fr_FR\Person.
  * [PhoneNumber](Faker_Provider_fr_CH_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_fr_CH_Text) - extends \Faker\Provider\fr_FR\Text.

### Faker\Provider\fr_FR

* Classes
  * [Address](Faker_Provider_fr_FR_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_fr_FR_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_fr_FR_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_fr_FR_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_fr_FR_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_fr_FR_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_fr_FR_Text) - extends \Faker\Provider\Text.

### Faker\Provider\he_IL

* Classes
  * [Address](Faker_Provider_he_IL_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_he_IL_Company) - extends \Faker\Provider\Company.
  * [Payment](Faker_Provider_he_IL_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_he_IL_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_he_IL_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\hr_HR

* Classes
  * [Address](Faker_Provider_hr_HR_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_hr_HR_Company) - extends \Faker\Provider\Company.
  * [Payment](Faker_Provider_hr_HR_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_hr_HR_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_hr_HR_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\hu_HU

* Classes
  * [Address](Faker_Provider_hu_HU_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_hu_HU_Company) - extends \Faker\Provider\Company.
  * [Payment](Faker_Provider_hu_HU_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_hu_HU_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_hu_HU_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_hu_HU_Text) - extends \Faker\Provider\Text.

### Faker\Provider\hy_AM

* Classes
  * [Address](Faker_Provider_hy_AM_Address) - extends \Faker\Provider\Address.
  * [Color](Faker_Provider_hy_AM_Color) - extends \Faker\Provider\Color.
  * [Company](Faker_Provider_hy_AM_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_hy_AM_Internet) - extends \Faker\Provider\Internet.
  * [Person](Faker_Provider_hy_AM_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_hy_AM_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\id_ID

* Classes
  * [Address](Faker_Provider_id_ID_Address) - extends \Faker\Provider\Address.
  * [Color](Faker_Provider_id_ID_Color) - extends \Faker\Provider\Color.
  * [Company](Faker_Provider_id_ID_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_id_ID_Internet) - extends \Faker\Provider\Internet.
  * [Person](Faker_Provider_id_ID_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_id_ID_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\is_IS

* Classes
  * [Address](Faker_Provider_is_IS_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_is_IS_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_is_IS_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_is_IS_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_is_IS_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_is_IS_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\it_CH

* Classes
  * [Address](Faker_Provider_it_CH_Address) - extends \Faker\Provider\it_IT\Address.
  * [Company](Faker_Provider_it_CH_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_it_CH_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_it_CH_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_it_CH_Person) - extends \Faker\Provider\it_IT\Person.
  * [PhoneNumber](Faker_Provider_it_CH_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_it_CH_Text) - extends \Faker\Provider\it_IT\Text.

### Faker\Provider\it_IT

* Classes
  * [Address](Faker_Provider_it_IT_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_it_IT_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_it_IT_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_it_IT_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_it_IT_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_it_IT_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_it_IT_Text) - extends \Faker\Provider\Text.

### Faker\Provider\ja_JP

* Classes
  * [Address](Faker_Provider_ja_JP_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_ja_JP_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_ja_JP_Internet) - extends \Faker\Provider\Internet.
  * [Person](Faker_Provider_ja_JP_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_ja_JP_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_ja_JP_Text) - extends \Faker\Provider\Text.

### Faker\Provider\ka_GE

* Classes
  * [Address](Faker_Provider_ka_GE_Address) - extends \Faker\Provider\Address.
  * [Color](Faker_Provider_ka_GE_Color) - extends \Faker\Provider\Color.
  * [Company](Faker_Provider_ka_GE_Company) - extends \Faker\Provider\Company.
  * [DateTime](Faker_Provider_ka_GE_DateTime) - extends \Faker\Provider\DateTime.
  * [Internet](Faker_Provider_ka_GE_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_ka_GE_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_ka_GE_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_ka_GE_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_ka_GE_Text) - extends \Faker\Provider\Text.

### Faker\Provider\kk_KZ

* Classes
  * [Address](Faker_Provider_kk_KZ_Address) - extends \Faker\Provider\Address.
  * [Color](Faker_Provider_kk_KZ_Color) - extends \Faker\Provider\Color.
  * [Company](Faker_Provider_kk_KZ_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_kk_KZ_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_kk_KZ_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_kk_KZ_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_kk_KZ_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_kk_KZ_Text) - extends \Faker\Provider\Text.

### Faker\Provider\ko_KR

* Classes
  * [Address](Faker_Provider_ko_KR_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_ko_KR_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_ko_KR_Internet) - extends \Faker\Provider\Internet.
  * [Person](Faker_Provider_ko_KR_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_ko_KR_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_ko_KR_Text) - extends \Faker\Provider\Text.

### Faker\Provider\lt_LT

* Classes
  * [Address](Faker_Provider_lt_LT_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_lt_LT_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_lt_LT_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_lt_LT_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_lt_LT_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_lt_LT_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\lv_LV

* Classes
  * [Address](Faker_Provider_lv_LV_Address) - extends \Faker\Provider\Address.
  * [Color](Faker_Provider_lv_LV_Color) - extends \Faker\Provider\Color.
  * [Internet](Faker_Provider_lv_LV_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_lv_LV_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_lv_LV_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_lv_LV_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\me_ME

* Classes
  * [Address](Faker_Provider_me_ME_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_me_ME_Company) - extends \Faker\Provider\Company.
  * [Payment](Faker_Provider_me_ME_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_me_ME_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_me_ME_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\mn_MN

* Classes
  * [Person](Faker_Provider_mn_MN_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_mn_MN_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\ms_MY

* Classes
  * [Address](Faker_Provider_ms_MY_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_ms_MY_Company) - extends \Faker\Provider\Company.
  * [Miscellaneous](Faker_Provider_ms_MY_Miscellaneous) - extends \Faker\Provider\Miscellaneous.
  * [Payment](Faker_Provider_ms_MY_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_ms_MY_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_ms_MY_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\nb_NO

* Classes
  * [Address](Faker_Provider_nb_NO_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_nb_NO_Company) - extends \Faker\Provider\Company.
  * [Payment](Faker_Provider_nb_NO_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_nb_NO_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_nb_NO_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\ne_NP

* Classes
  * [Address](Faker_Provider_ne_NP_Address) - extends \Faker\Provider\Address.
  * [Internet](Faker_Provider_ne_NP_Internet) - extends \Faker\Provider\Internet.
  * [Person](Faker_Provider_ne_NP_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_ne_NP_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\nl_BE

* Classes
  * [Address](Faker_Provider_nl_BE_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_nl_BE_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_nl_BE_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_nl_BE_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_nl_BE_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_nl_BE_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_nl_BE_Text) - extends \Faker\Provider\Text.

### Faker\Provider\nl_NL

* Classes
  * [Address](Faker_Provider_nl_NL_Address) - extends \Faker\Provider\Address.
  * [Color](Faker_Provider_nl_NL_Color) - extends \Faker\Provider\Color.
  * [Company](Faker_Provider_nl_NL_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_nl_NL_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_nl_NL_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_nl_NL_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_nl_NL_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_nl_NL_Text) - extends \Faker\Provider\Text.

### Faker\Provider\pl_PL

* Classes
  * [Address](Faker_Provider_pl_PL_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_pl_PL_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_pl_PL_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_pl_PL_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_pl_PL_Person) - Most popular first and last names published by Ministry of the Interior:
  * [PhoneNumber](Faker_Provider_pl_PL_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_pl_PL_Text) - extends \Faker\Provider\Text.

### Faker\Provider\pt_BR

* Classes
  * [Address](Faker_Provider_pt_BR_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_pt_BR_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_pt_BR_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_pt_BR_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_pt_BR_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_pt_BR_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

* Functions
  * [check_digit](Faker_Provider_pt_BR_check_digit) - Calculates one MOD 11 check digit based on customary Brazilian algorithms.

### Faker\Provider\pt_PT

* Classes
  * [Address](Faker_Provider_pt_PT_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_pt_PT_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_pt_PT_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_pt_PT_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_pt_PT_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_pt_PT_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\ro_MD

* Classes
  * [Address](Faker_Provider_ro_MD_Address) - extends \Faker\Provider\Address.
  * [Payment](Faker_Provider_ro_MD_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_ro_MD_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_ro_MD_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_ro_MD_Text) - extends \Faker\Provider\Text.

### Faker\Provider\ro_RO

* Classes
  * [Address](Faker_Provider_ro_RO_Address) - extends \Faker\Provider\Address.
  * [Payment](Faker_Provider_ro_RO_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_ro_RO_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_ro_RO_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_ro_RO_Text) - extends \Faker\Provider\Text.

### Faker\Provider\ru_RU

* Classes
  * [Address](Faker_Provider_ru_RU_Address) - extends \Faker\Provider\Address.
  * [Color](Faker_Provider_ru_RU_Color) - extends \Faker\Provider\Color.
  * [Company](Faker_Provider_ru_RU_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_ru_RU_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_ru_RU_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_ru_RU_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_ru_RU_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_ru_RU_Text) - extends \Faker\Provider\Text.

### Faker\Provider\sk_SK

* Classes
  * [Address](Faker_Provider_sk_SK_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_sk_SK_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_sk_SK_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_sk_SK_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_sk_SK_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_sk_SK_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\sl_SI

* Classes
  * [Address](Faker_Provider_sl_SI_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_sl_SI_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_sl_SI_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_sl_SI_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_sl_SI_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_sl_SI_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\sr_Cyrl_RS

* Classes
  * [Address](Faker_Provider_sr_Cyrl_RS_Address) - extends \Faker\Provider\Address.
  * [Payment](Faker_Provider_sr_Cyrl_RS_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_sr_Cyrl_RS_Person) - extends \Faker\Provider\Person.

### Faker\Provider\sr_Latn_RS

* Classes
  * [Address](Faker_Provider_sr_Latn_RS_Address) - extends \Faker\Provider\Address.
  * [Payment](Faker_Provider_sr_Latn_RS_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_sr_Latn_RS_Person) - extends \Faker\Provider\Person.

### Faker\Provider\sr_RS

* Classes
  * [Address](Faker_Provider_sr_RS_Address) - extends \Faker\Provider\Address.
  * [Payment](Faker_Provider_sr_RS_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_sr_RS_Person) - extends \Faker\Provider\Person.

### Faker\Provider\sv_SE

* Classes
  * [Address](Faker_Provider_sv_SE_Address) - extends \Faker\Provider\Address.
  * [Company](Faker_Provider_sv_SE_Company) - extends \Faker\Provider\Company.
  * [Payment](Faker_Provider_sv_SE_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_sv_SE_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_sv_SE_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\th_TH

* Classes
  * [Address](Faker_Provider_th_TH_Address) - extends \Faker\Provider\Address.
  * [Color](Faker_Provider_th_TH_Color) - extends \Faker\Provider\Color.
  * [Company](Faker_Provider_th_TH_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_th_TH_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_th_TH_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_th_TH_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_th_TH_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\tr_TR

* Classes
  * [Address](Faker_Provider_tr_TR_Address) - extends \Faker\Provider\Address.
  * [Color](Faker_Provider_tr_TR_Color) - extends \Faker\Provider\Color.
  * [Company](Faker_Provider_tr_TR_Company) - extends \Faker\Provider\Company.
  * [DateTime](Faker_Provider_tr_TR_DateTime) - extends \Faker\Provider\DateTime.
  * [Internet](Faker_Provider_tr_TR_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_tr_TR_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_tr_TR_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_tr_TR_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\uk_UA

* Classes
  * [Address](Faker_Provider_uk_UA_Address) - extends \Faker\Provider\Address.
  * [Color](Faker_Provider_uk_UA_Color) - extends \Faker\Provider\Color.
  * [Company](Faker_Provider_uk_UA_Company) - extends \Faker\Provider\Company.
  * [Internet](Faker_Provider_uk_UA_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_uk_UA_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_uk_UA_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_uk_UA_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_uk_UA_Text) - extends \Faker\Provider\Text.

### Faker\Provider\vi_VN

* Classes
  * [Address](Faker_Provider_vi_VN_Address) - extends \Faker\Provider\Address.
  * [Color](Faker_Provider_vi_VN_Color) - extends \Faker\Provider\Color.
  * [Internet](Faker_Provider_vi_VN_Internet) - extends \Faker\Provider\Internet.
  * [Person](Faker_Provider_vi_VN_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_vi_VN_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\zh_CN

* Classes
  * [Address](Faker_Provider_zh_CN_Address) - extends \Faker\Provider\Address.
  * [Color](Faker_Provider_zh_CN_Color) - extends \Faker\Provider\Color.
  * [Company](Faker_Provider_zh_CN_Company) - extends \Faker\Provider\Company.
  * [DateTime](Faker_Provider_zh_CN_DateTime) - extends \Faker\Provider\DateTime.
  * [Internet](Faker_Provider_zh_CN_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_zh_CN_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_zh_CN_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_zh_CN_PhoneNumber) - extends \Faker\Provider\PhoneNumber.

### Faker\Provider\zh_TW

* Classes
  * [Address](Faker_Provider_zh_TW_Address) - extends \Faker\Provider\Address.
  * [Color](Faker_Provider_zh_TW_Color) - extends \Faker\Provider\Color.
  * [Company](Faker_Provider_zh_TW_Company) - extends \Faker\Provider\Company.
  * [DateTime](Faker_Provider_zh_TW_DateTime) - extends \Faker\Provider\DateTime.
  * [Internet](Faker_Provider_zh_TW_Internet) - extends \Faker\Provider\Internet.
  * [Payment](Faker_Provider_zh_TW_Payment) - extends \Faker\Provider\Payment.
  * [Person](Faker_Provider_zh_TW_Person) - extends \Faker\Provider\Person.
  * [PhoneNumber](Faker_Provider_zh_TW_PhoneNumber) - extends \Faker\Provider\PhoneNumber.
  * [Text](Faker_Provider_zh_TW_Text) - extends \Faker\Provider\Text.