# Initializing your product attributes repository

## Dependencies

Your repository will need one direct dependency:
- A product attribute query builder

### Instanciating your product attributes query builder

```php
<?php

use Luni\Component\MagentoDriver\QueryBuilder\Doctrine\ProductAttributeQueryBuilder;

$productQueryBuilder = new ProductAttributeQueryBuilder(
    $connection,
    ProductAttributeQueryBuilder::getDefaultTable(),
    ProductAttributeQueryBuilder::getDefaultExtraTable(),
    ProductAttributeQueryBuilder::getDefaultVariantTable(),
    ProductAttributeQueryBuilder::getDefaultFamilyTable(),
    ProductAttributeQueryBuilder::getDefaultFields(),
    ProductAttributeQueryBuilder::getDefaultExtraFields()
);
```