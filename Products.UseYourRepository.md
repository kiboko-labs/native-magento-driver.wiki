# Using your product repository

## Fetching one product by identifier (SKU)

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductInterface;
use Luni\Component\MagentoDriver\Repository\ProductRepositoryInterface;

/** @var ProductRepositoryInterface $productRepository */

/** @var ProductInterface $product */
$product = $productRepository->findOneByIdentifier('REF-012345');
```

## Fetching one product by id

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductInterface;
use Luni\Component\MagentoDriver\Repository\ProductRepositoryInterface;

/** @var ProductRepositoryInterface $productRepository */

/** @var ProductInterface $product */
$product = $productRepository->findOneById(1337);
```

## Fetching multiple products by identifier (SKU)

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductInterface;
use Luni\Component\MagentoDriver\Repository\ProductRepositoryInterface;

/** @var ProductRepositoryInterface $productRepository */

/** @var Collection|ProductInterface[] $productList */
$productList = $productRepository->findAllByIdentifier(['REF-012345', 'REF-012345-S', 'REF-012345-M', 'REF-012345-L', 'REF-456789']);
```

## Fetching multiple products by id

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductInterface;
use Luni\Component\MagentoDriver\Repository\ProductRepositoryInterface;

/** @var ProductRepositoryInterface $productRepository */

/** @var Collection|ProductInterface[] $productList */
$productList = $productRepository->findAllById([1337, 2345, 7654, 10234, 234]);
```

## Fetching multiple products by family

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductInterface;
use Luni\Component\MagentoDriver\Model\FamilyInterface;
use Luni\Component\MagentoDriver\Repository\ProductRepositoryInterface;

/** @var FamilyInterface $family */
/** @var ProductRepositoryInterface $productRepository */

/** @var Collection|ProductInterface[] $productList */
$productList = $productRepository->findAllByFamily($family);
```

## Fetching multiple products by category

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductInterface;
use Luni\Component\MagentoDriver\Entity\CategoryInterface;
use Luni\Component\MagentoDriver\Repository\ProductRepositoryInterface;

/** @var CategoryInterface $category */
/** @var ProductRepositoryInterface $productRepository */

/** @var Collection|ProductInterface[] $productList */
$productList = $productRepository->findAllByCategory($category);
```

## Fetching multiple products by product type

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductInterface;
use Luni\Component\MagentoDriver\Repository\ProductRepositoryInterface;

/** @var ProductRepositoryInterface $productRepository */

/** @var Collection|ProductInterface[] $productList */
$productList = $productRepository->findAllByType('simple');
```

## Fetching all products

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductInterface;
use Luni\Component\MagentoDriver\Repository\ProductRepositoryInterface;

/** @var ProductRepositoryInterface $productRepository */

/** @var Collection|ProductInterface[] $productList */
$productList = $productRepository->findAll();
```