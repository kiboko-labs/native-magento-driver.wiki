# Initializing your product repository

## Dependencies

Your repository will need 2 direct dependencies:
- A product query builder
- A product factory

There will be other indirect dependencies:
- A Doctrine2 DBAL connection object
- An instance of `Luni\Component\MagentoDriver\Repository\FamilyRepositoryInterface`

### Instanciating your product query builder

```php
<?php

use Luni\Component\MagentoDriver\QueryBuilder\Doctrine\ProductQueryBuilder;

$productQueryBuilder = new ProductQueryBuilder(
    $connection,
    ProductQueryBuilder::getDefaultTable(),
    ProductQueryBuilder::getDefaultFamilyTable(),
    ProductQueryBuilder::getDefaultCategoryProductTable(),
    ProductQueryBuilder::getDefaultFields()
);
```

### Instanciating your product factory

The product factory comes in to build the products objects.
 
As long as you may need to use your own product types, the API gives you the control of the way objects are created.

```php
<?php

use Luni\Component\MagentoDriver\Repository\FamilyRepositoryInterface;
use Luni\Component\MagentoDriver\Factory\StandardProductFactory;
use Luni\Component\MagentoDriver\Entity\Product\SimpleProduct;
use Luni\Component\MagentoDriver\Entity\Product\ConfigurableProduct;

/** @var FamilyRepositoryInterface $familyRepository */

$productFactory = new StandardProductFactory();

$factory->addBuilder('simple', function($type, array $options) use($familyRepository) {
    return SimpleProduct::buildNewWith(
        $options['entity_id'],
        $options['sku'],
        $familyRepository->findOneById($options['attribute_set_id']),
        new DateTimeImmutable($options['created_at']),
        new DateTimeImmutable($options['updated_at'])
    );
});

$factory->addBuilder('configurable', function($type, array $options) use($familyRepository) {
    return ConfigurableProduct::buildNewWith(
        $options['entity_id'],
        $options['sku'],
        $familyRepository->findOneById($options['attribute_set_id']),
        new DateTimeImmutable($options['created_at']),
        new DateTimeImmutable($options['updated_at'])
    );
});

// Add more builders to your factory if needed
```

## Full code

```php
<?php

use Luni\Component\MagentoDriver\Entity\Product\SimpleProduct;
use Luni\Component\MagentoDriver\Entity\Product\ConfigurableProduct;
use Luni\Component\MagentoDriver\Factory\StandardProductFactory;
use Luni\Component\MagentoDriver\QueryBuilder\Doctrine\ProductQueryBuilder;
use Luni\Component\MagentoDriver\Repository\Doctrine\FamilyRepository;
use Luni\Component\MagentoDriver\Repository\Doctrine\ProductRepository;
use Luni\Component\MagentoDriver\Repository\FamilyRepositoryInterface;

/** @var FamilyRepositoryInterface $familyRepository */

$productFactory = new StandardProductFactory();

$factory->addBuilder('simple', function($type, array $options) use($familyRepository) {
    return SimpleProduct::buildNewWith(
        $options['entity_id'],
        $options['sku'],
        $familyRepository->findOneById($options['attribute_set_id']),
        new DateTimeImmutable($options['created_at']),
        new DateTimeImmutable($options['updated_at'])
    );
});

$factory->addBuilder('configurable', function($type, array $options) use($familyRepository) {
    return ConfigurableProduct::buildNewWith(
        $options['entity_id'],
        $options['sku'],
        $familyRepository->findOneById($options['attribute_set_id']),
        new DateTimeImmutable($options['created_at']),
        new DateTimeImmutable($options['updated_at'])
    );
});

$productQueryBuilder = new ProductQueryBuilder(
    $connection,
    ProductQueryBuilder::getDefaultTable(),
    ProductQueryBuilder::getDefaultFamilyTable(),
    ProductQueryBuilder::getDefaultCategoryProductTable(),
    ProductQueryBuilder::getDefaultFields()
);

$productRepository = new ProductRepository(
    $connection,
    $productQueryBuilder,
    $productFactory
);
```