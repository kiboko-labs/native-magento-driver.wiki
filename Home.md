This documentation is about describing the use of a fast Magento connector, using Doctrine 2 DBAL.

It could be considered for some parts as an ORM and for others an ODM, due to Magento's EAV architecture.

It is targeted for high volume data synchronization, not to be a replacement for Magento's native API.
  
## Product attributes

### Fetching

* [Initialize the product attributes repository](ProductAttributes.InitializeYourRepository)
* [Fetching product attributes from the repository](ProductAttributes.UseYourRepository)
  * [Fetching one by code](ProductAttributes.UseYourRepository#finding-one-product-attribute-by-code)
  * [Fetching one by id](ProductAttributes.UseYourRepository#finding-one-product-attribute-by-id)
  * [Fetching multiple by code](ProductAttributes.UseYourRepository#finding-multiple-product-attributes-by-code)
  * [Fetching multiple by id](ProductAttributes.UseYourRepository#finding-multiple-product-attributes-by-id)
  * [Fetching everything](ProductAttributes.UseYourRepository#fetching-all-product-attributes)
  * [Fetching all by product](ProductAttributes.UseYourRepository#fetching-all-product-attributes-by-product)
  * [Fetching all configurable by product](ProductAttributes.UseYourRepository#fetching-all-configurable-product-attributes-by-product)
  * [Fetching all by family](ProductAttributes.UseYourRepository#fetching-all-product-attributes-by-family)
  * [Fetching all configurable by family](ProductAttributes.UseYourRepository#fetching-all-configurable-product-attributes-by-family)

## Products

### Fetching

#### The product repository

* [Initialize the product repository](Products.InitializeYourRepository)
  * [Instanciating your product query builder](Products.InitializeYourRepository#Instanciating-your-product-query-builder)
  * [Instanciating your product factory](Products.InitializeYourRepository#Instanciating-your-product-factory)
* [Fetching products from the repository](Products.UseYourRepository)
  * [Fetching one by identifier (SKU)](ProductAttributes.UseYourRepository#finding-one-product-by-identifier-sku)
  * [Fetching one by id](ProductAttributes.UseYourRepository#finding-one-product-by-id)
  * [Fetching all by identifier (SKU)](ProductAttributes.UseYourRepository#finding-multiple-products-by-identifier-sku)
  * [Fetching all by id](ProductAttributes.UseYourRepository#finding-multiple-products-by-id)
  * [Fetching all by family](ProductAttributes.UseYourRepository#finding-multiple-products-by-family)
  * [Fetching everything](ProductAttributes.UseYourRepository#finding-all-products)

#### The product attributes values repository

* [Initialize the values repository](ProductAttributeValues.InitializeYourRepository)

### Persisting data
