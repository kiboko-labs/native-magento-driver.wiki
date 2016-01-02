# Using your product repository

## Finding one product by identifier (SKU)

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductInterface;
use Luni\Component\MagentoDriver\Repository\ProductRepositoryInterface;

/** @var ProductRepositoryInterface $productRepository */

/** @var ProductInterface $product */
$product = $productRepository->findOneByIdentifier('REF-012345');
```

## Finding one product by id

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductInterface;
use Luni\Component\MagentoDriver\Repository\ProductRepositoryInterface;

/** @var ProductRepositoryInterface $productRepository */

/** @var ProductInterface $product */
$product = $productRepository->findOneById(1337);
```

## Finding multiple products by identifier (SKU)

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductInterface;
use Luni\Component\MagentoDriver\Repository\ProductRepositoryInterface;

/** @var ProductRepositoryInterface $productRepository */

/** @var Collection|ProductInterface[] $productList */
$productList = $productRepository->findAllByIdentifier(['REF-012345', 'REF-012345-S', 'REF-012345-M', 'REF-012345-L', 'REF-456789']);
```

## Finding multiple products by id

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductInterface;
use Luni\Component\MagentoDriver\Repository\ProductRepositoryInterface;

/** @var ProductRepositoryInterface $productRepository */

/** @var Collection|ProductInterface[] $productList */
$productList = $productRepository->findAllById([1337, 2345, 7654, 10234, 234]);
```

## Finding multiple products by family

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

## Finding multiple products by category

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

## Finding multiple products by product type

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductInterface;
use Luni\Component\MagentoDriver\Repository\ProductRepositoryInterface;

/** @var ProductRepositoryInterface $productRepository */

/** @var Collection|ProductInterface[] $productList */
$productList = $productRepository->findAllByType('simple');
```

## Finding multiple products by product type

```php
<?php

use Luni\Component\MagentoDriver\Entity\ProductInterface;
use Luni\Component\MagentoDriver\Repository\ProductRepositoryInterface;

/** @var ProductRepositoryInterface $productRepository */

/** @var Collection|ProductInterface[] $productList */
$productList = $productRepository->findAll();
```