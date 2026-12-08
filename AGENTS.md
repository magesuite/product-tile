# MageSuite_ProductTile

## Overview

- Module: `MageSuite_ProductTile`
- Namespace: `MageSuite\ProductTile`
- Package: `creativestyle/magesuite-product-tile`
- GitLab repo: `magesuite/product-tile`
- Project: reusable MageSuite module
- Depends on (`module.xml` declares only `Magento_Catalog`):
  - `creativestyle/magesuite-discount` (composer, not in sequence): `Helper\Discount` for the discount badge
  - `MageSuite_Frontend` (not declared): `Helper\Product::getReviewSummary()`
  - `MageSuite_ThemeHelpers` (not declared): `Block\Icon`, `Helper\ImageType` in templates
  - `Magento_Swatches`, `Magento_Wishlist`, `Magento_Review`, `Magento_InventorySalesApi`, `Magento_InventorySalesAdminUi`, `Magento_ConfigurableProduct`, `Magento_GroupedProduct`, `Magento_Bundle` (not declared)
- Admin config: MageSuite tab, section `product_tile` (groups `thumbnail_gallery`, `cache`)
- ACL: `MageSuite_ProductTile::configure_product_tile`
- Config reader: `Helper/Configuration.php`

## Summary

Provides the MageSuite product tile: one cached block `product.tile` built from layout-defined containers and fragments (image, gallery, name, price, swatches, stock, reviews, badges, add-to-cart/wishlist/compare, wishlist actions) that every listing renders with `$tileBlock->render($product)`. Fragments can be limited to "areas" (category, wishlist, navigation…) and contribute their own cache key parts, so the whole tile HTML is cached per product, store, customer group and currency. Other modules add badges by implementing `BadgeInterface`.

## Features

### 1. Tile block and layout tree

- Entry: `view/frontend/layout/product_tile.xml` (handle merged on every page via `default.xml` and into `elasticsuite_recommender_ajax.xml`); `Block/Tile.php` (template `tile.phtml`), `Block/Tile/Container.php`, `Block/Tile/Fragment.php` (extends `ListProduct`)
- Callers: theme-creativeshop listing, wishlist, navigation and ElasticSuite templates, magesuite-content-constructor-frontend product teaser, magesuite-instant-purchase, magesuite-quick-reorder; they call `setAreas([...])`, `setSection('...')`, `setIterator()`, then `render($product)`
- Logic:
  - `supported_areas` / `unsupported_areas` arguments decide per container/fragment whether it renders for the tile's `areas`
  - `sections` argument on `product.tile` overrides tile data per section (`getSectionData()`: section value → plain data)
  - containers render nothing unless a child produced output or `render_empty` is set; `is_inert` adds `inert` (KRG-3152)
  - badges: `fragments/badge.phtml` with a `view_model` implementing `Block/Tile/Fragment/BadgeInterface` (`isVisible`, `getValue`, `getCssModifier`); core badges `Badge/Discount.php`, `Badge/IsNew.php`; magesuite-product-positive-indicators adds free shipping and popular
- Gotchas:
  - `Tile::$globalData` is static: data passed to any `Tile` constructor is merged into every later tile instance of the request
  - `Container::toHtml()` and `Fragment::toHtml()` return `_loadCache()` directly, skipping the standard `toHtml()` events and `_beforeToHtml()` of `ListProduct`
  - fragment `getAddToCartUrl()` adds `from_tile`; plugin `Plugin/Checkout/Helper/Cart/RemoveInCartParameterFromAddToCart.php` (`afterGetAddUrl`, global, no sortOrder) strips `/in_cart/1` and `/from_tile/1` again

### 2. Tile cache (MGS-5639, HAAR-4911, MGS-5401)

- Entry: `Block/Tile::getCacheKey()`, `getCacheKeyInfo()`, `getCacheLifetime()`; `Service/CacheKeyPrefixGenerator.php`, `Service/CacheKeyGenerator.php`; per-fragment `cache_key_model` (`Cache/CacheKeyModel.php` implementations `Cache/Price.php`, `Cache/Image.php`, `Cache/WishlistItem.php`)
- Config: `product_tile/cache/cache_lifetime` (default `86400`, `0` disables cache), `include_customer_group_in_cache_key` (`1`), `limit_image_variations_in_cache_key` (`1`)
- Logic:
  - key = `TILE_<store>_<customer group>_<currency>_<product id>_<sha1 of key info>`; key info = `product_tile`, product ID, section (only when the section is customised), `special_description`, and all fragment cache key parts
  - `Cache/Price`: special price, store, currency, view mode, customer group (when enabled)
  - `Cache/Image`: hashes of request filter values of swatch attributes with "update product preview image"; with the limit flag only for configurables, values sorted to reduce variants (HAAR-4911)
  - `Cache/WishlistItem`: wishlist/item ID, qty with 4 decimals, buy request hash, comment (MGS-5401)
  - identities: product identities without the generic `cat_p` tag
- Gotchas:
  - the key prefix always contains the customer group, so `include_customer_group_in_cache_key = 0` does not reduce the number of tile cache entries
  - `cache_lifetime` is read at default scope although the field is shown on website/store
  - magesuite-product-tile-warmup scans Redis for the `TILE_<store>_<group>_<currency>_` prefix; changing the key format breaks the warmup silently
  - customer session is injected as a Proxy in `etc/frontend/di.xml` (MGS-5791)

### 3. Fragment view models and helpers

- `Model/Tile/Fragment/Stock.php` (tile view model): non-simple products count as salable when out-of-stock products are hidden; simple products need `isSaleable()` and salable qty > 0 in the current website stock (or a preloaded `quantity`) (RK-2322)
- `Model/Tile/Fragment/Review.php`: active stars and review count from `MageSuite\Frontend\Helper\Product`, memoised per product
- `Model/Tile/Fragment/Gallery/Images.php`: thumbnail gallery (`ifconfig product_tile/thumbnail_gallery/enabled`, default `0`), base image first, hidden images skipped; image IDs in `etc/view.xml`
- `Helper/AddToCart::canBeConfigured()`: configurable, grouped and bundle products link to the PDP instead of adding to cart
- Observer `Observer/AddMediaGalleryToProductWishlist.php` (`wishlist_item_collection_products_after_load`, frontend) loads media gallery for wishlist tiles
- Plugin `Plugin/Swatches/Block/Product/Renderer/Listing/Configurable/InjectConfigurableViewModel.php` (`aroundGetData`, global, no sortOrder) supplies `configurable_view_model` to the listing swatch renderer
- Plugin `Plugin/Catalog/Helper/Product/Compare/RemoveUencFromAddToCompareParameters.php` (`afterGetPostDataParams`, global, no sortOrder) drops `uenc` so the compare link stays cache-friendly
- `fragments/image.phtml`: `category_lazy_load_image_from_nth_tile` argument enables eager loading of the first tiles on category pages (KRA-1151)

## Dead code

- `etc/frontend/routes.xml` front name `tile` has no controllers in this module (magesuite-product-tile-warmup registers the same route ID for `tile/warmup`); `view/frontend/layout/tile_product_index.xml` references `MageSuite_ProductTile::products.phtml`, which does not exist

## Known inaccuracies

- `etc/changelog.xml`: tag 2.4.7 is dated after 2.4.8
- `RemoveUencFromAddToCompareParameters` uses `json_decode()`/`json_encode()`

## Tests

- Integration: `Test/Integration/Cache/` (image and price cache keys), `Model/Tile/Fragment/StockTest.php`, compare `uenc` plugin
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-product-tile/Test/Integration/` (run as in `mgs-cli`)
- Not covered: area/section rendering, wishlist cache key, badges
