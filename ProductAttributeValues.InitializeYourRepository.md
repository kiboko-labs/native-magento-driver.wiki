# Initializing your product attributes repository

## Architecture

The attributes values repository is a facade to multiple, and yet different, repositories.
 
Due to the design of Magento's database, each value type is stored in a specialized database table. Each table has its own repository.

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

## The backend repository broker

### Dependencies

### Instanciating your product attributes value broker

```php
use Luni\Component\MagentoDriver\Broker\ProductAttributeValueRepositoryBroker;
```

## The attribute value repository (backend worker)

### Dependencies

Your repository will need 4 direct dependency:
- A Doctrine2 DBAL connection object
- A product attribute value query builder
- An attribute repository
- An attribute value factory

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

## Full code