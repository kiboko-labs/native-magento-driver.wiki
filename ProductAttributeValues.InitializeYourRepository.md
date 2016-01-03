# Initializing your product attributes repository

## Architecture

The attributes values repository is a facade to multiple repositories, including varchar, text, decimal, integer, datetime and medias.
 
Due to the design of Magento's database, each value type is stored in a specialized database table. Each of these tables has its own repository.

[TL;DR](#full-code)

## The repository facade

### Dependencies

Your repository will need one direct dependency:
- An [attribute value repository broker](#the-backend-repository-broker)

### Instanciating your product attributes value facade

```php
<?php

use Luni\Component\MagentoDriver\Repository\ProductAttributeValueRepositoryFacade;

/** @var ProductAttributeValueRepositoryBrokerInterface $broker */

/** @var ProductAttributeValueRepositoryBrokerInterface $broker */
$productAttributeValueRepositoryFacade = new ProductAttributeValueRepositoryFacade($broker);
```

## The backend repository broker (backend selection)

The broker is in charge of selecting the right backend table to store the datas in.

### Dependencies

This object has no dependencies.

### Instanciating your product attributes value broker

```php
<?php

use Luni\Component\MagentoDriver\Broker\ProductAttributeValueRepositoryBroker;
use Luni\Component\MagentoDriver\Repository\Doctrine\ProductAttributeValueRepository;

/** @var ProductAttributeValueRepository $datetimeAttributeValueRepository */
/** @var ProductAttributeValueRepository $decimalAttributeValueRepository */
/** @var ProductAttributeValueRepository $integerAttributeValueRepository */
/** @var ProductAttributeValueRepository $textAttributeValueRepository */
/** @var ProductAttributeValueRepository $varcharAttributeValueRepository */

$broker = new ProductAttributeValueRepositoryBroker();

$broker->addRepository($datetimeAttributeValueRepository, function(AttributeInterface $attribute) {
    return $attribute->getBackendType() === 'datetime';
});
$broker->addRepository($decimalAttributeValueRepository, function(AttributeInterface $attribute) {
    return $attribute->getBackendType() === 'decimal';
});
$broker->addRepository($integerAttributeValueRepository, function(AttributeInterface $attribute) {
    return $attribute->getBackendType() === 'int';
});
$broker->addRepository($textAttributeValueRepository, function(AttributeInterface $attribute) {
    return $attribute->getBackendType() === 'text';
});
$broker->addRepository($varcharAttributeValueRepository, function(AttributeInterface $attribute) {
    return $attribute->getBackendType() === 'varchar';
});
```

## The attribute value repository (backend worker)

### Dependencies

Your repository will need 4 direct dependency:
- A Doctrine2 DBAL connection object
- [A product attribute value query builder](#instanciating-your-product-attributes-query-builder)
- [An attribute repository](ProductAttributes.InitializeYourRepository)
- [An attribute value factory](ProductAttributes.InitializeYourRepository)

### Instanciating your product attributes query builder

```php
<?php

use Doctrine\DBAL\Connection;
use Luni\Component\MagentoDriver\QueryBuilder\Doctrine\ProductAttributeValueQueryBuilder;

/** @var ProductAttributeValueQueryBuilder $varcharQueryBuilder */
$varcharQueryBuilder = new ProductAttributeValueQueryBuilder(
    $connection,
    ProductAttributeValueQueryBuilder::getDefaultTable('varchar'),
    ProductAttributeValueQueryBuilder::getDefaultVariantAxisTable(),
    ProductAttributeValueQueryBuilder::getDefaultFields()
);
```

### Instanciating your product attributes repository

```php
<?php

use Doctrine\DBAL\Connection;
use Luni\Component\MagentoDriver\Factory\ProductAttributeValueFactoryInterface;
use Luni\Component\MagentoDriver\QueryBuilder\Doctrine\ProductAttributeValueQueryBuilderInterface;
use Luni\Component\MagentoDriver\Repository\Doctrine\ProductAttributeValueRepository;
use Luni\Component\MagentoDriver\Repository\ProductAttributeRepositoryInterface;

/** @var ProductAttributeValueQueryBuilderInterface $queryBuilder */
/** @var ProductAttributeRepositoryInterface $attributeRepository */
/** @var ProductAttributeValueFactoryInterface $attributeValueFactory */

$repository = new ProductAttributeValueRepository(
    $connection,
    $queryBuilder,
    $attributeRepository,
    $attributeValueFactory
);
```

## Full code