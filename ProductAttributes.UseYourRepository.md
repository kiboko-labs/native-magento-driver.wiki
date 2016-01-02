# Using your product attribuets repository

## Fetching one product attribute by code

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductAttributeInterface;
use Luni\Component\MagentoDriver\Repository\ProductAttributeRepositoryInterface;

/** @var ProductAttributeRepositoryInterface $productAttributeRepository */

/** @var ProductAttributeInterface $productAttribute */
$productAttribute = $productAttributeRepository->findOneByCode('name');
```

## Fetching one product attribute by id

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductAttributeInterface;
use Luni\Component\MagentoDriver\Repository\ProductAttributeRepositoryInterface;

/** @var ProductAttributeRepositoryInterface $productAttributeRepository */

/** @var ProductAttributeInterface $productAttribute */
$productAttribute = $productAttributeRepository->findOneById(48);
```

## Fetching multiple product attributes by code

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductAttributeInterface;
use Luni\Component\MagentoDriver\Repository\ProductAttributeRepositoryInterface;

/** @var ProductAttributeRepositoryInterface $productAttributeRepository */

/** @var Collection|ProductAttributeInterface[] $productAttributeList */
$productAttributeList = $productRepository->findAllByCode(['name', 'description', 'short_description', 'news_from_date']);
```

## Fetching multiple product attributes by id

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductAttributeInterface;
use Luni\Component\MagentoDriver\Repository\ProductAttributeRepositoryInterface;

/** @var ProductAttributeRepositoryInterface $productAttributeRepository */

/** @var Collection|ProductAttributeInterface[] $productAttributeList */
$productAttributeList = $productRepository->findAllByCode([73, 43, 56, 23]);
```

## Fetching all product attributes

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductAttributeInterface;
use Luni\Component\MagentoDriver\Repository\ProductAttributeRepositoryInterface;

/** @var ProductAttributeRepositoryInterface $productAttributeRepository */

/** @var Collection|ProductAttributeInterface[] $productAttributeList */
$productAttributeList = $productRepository->findAll();
```

## Fetching all product attributes by product

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductInterface;
use Luni\Component\MagentoDriver\Entity\ProductAttributeInterface;
use Luni\Component\MagentoDriver\Repository\ProductAttributeRepositoryInterface;

/** @var ProductInterface $product */
/** @var ProductAttributeRepositoryInterface $productAttributeRepository */

/** @var Collection|ProductAttributeInterface[] $productAttributeList */
$productAttributeList = $productRepository->findAllByEntity($product);
```

## Fetching all configurable product attributes by product

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductInterface;
use Luni\Component\MagentoDriver\Entity\ProductAttributeInterface;
use Luni\Component\MagentoDriver\Repository\ProductAttributeRepositoryInterface;

/** @var ProductInterface $product */
/** @var ProductAttributeRepositoryInterface $productAttributeRepository */

/** @var Collection|ProductAttributeInterface[] $productAttributeList */
$productAttributeList = $productRepository->findAllVariantAxisByEntity($product);
```

## Fetching all product attributes by family

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductAttributeInterface;
use Luni\Component\MagentoDriver\Model\FamilyInterface;
use Luni\Component\MagentoDriver\Repository\ProductAttributeRepositoryInterface;

/** @var FamilyInterface $family */
/** @var ProductAttributeRepositoryInterface $productAttributeRepository */

/** @var Collection|ProductAttributeInterface[] $productAttributeList */
$productAttributeList = $productRepository->findAllByFamily($family);
```

## Fetching all mandatory product attributes by family

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductAttributeInterface;
use Luni\Component\MagentoDriver\Model\FamilyInterface;
use Luni\Component\MagentoDriver\Repository\ProductAttributeRepositoryInterface;

/** @var FamilyInterface $family */
/** @var ProductAttributeRepositoryInterface $productAttributeRepository */

/** @var Collection|ProductAttributeInterface[] $productAttributeList */
$productAttributeList = $productRepository->findAllMandatoryByFamily($family);
```