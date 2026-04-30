# AimaneCouissi_AdminGridInlineEditingDisable

[![Latest Stable Version](http://poser.pugx.org/aimanecouissi/module-admin-grid-inline-editing-disable/v)](https://packagist.org/packages/aimanecouissi/module-admin-grid-inline-editing-disable) [![Total Downloads](http://poser.pugx.org/aimanecouissi/module-admin-grid-inline-editing-disable/downloads)](https://packagist.org/packages/aimanecouissi/module-admin-grid-inline-editing-disable) [![Magento Version](https://img.shields.io/badge/magento-2.4.x-E68718)](https://packagist.org/packages/aimanecouissi/module-admin-grid-inline-editing-disable) [![License](http://poser.pugx.org/aimanecouissi/module-admin-grid-inline-editing-disable/license)](https://packagist.org/packages/aimanecouissi/module-admin-grid-inline-editing-disable) [![PHP Version Require](http://poser.pugx.org/aimanecouissi/module-admin-grid-inline-editing-disable/require/php)](https://packagist.org/packages/aimanecouissi/module-admin-grid-inline-editing-disable)

Disables inline editing on the **Customers**, **Customer Addresses**, **Pages**, **Blocks**, **URL Rewrites**,
**Inventory Sources**, and **Inventory Stocks** Admin grids. The module also covers the Adobe Commerce B2B **Companies**
grid when that module is installed, keeping these listings as navigation-only grids instead of inline-editable grids.

## Installation

```bash
composer require aimanecouissi/module-admin-grid-inline-editing-disable
bin/magento module:enable AimaneCouissi_AdminGridInlineEditingDisable
bin/magento setup:upgrade
bin/magento cache:flush
```

## Usage

The **Customers**, **Customer Addresses**, **Pages**, **Blocks**, **URL Rewrites**, **Inventory Sources**, and
**Inventory Stocks** Admin grids keep their normal row navigation, but row clicks no longer activate inline editors.

The **Companies** grid receives the same inline editing disablement when Adobe Commerce B2B is installed.

## Uninstall

```bash
bin/magento module:disable AimaneCouissi_AdminGridInlineEditingDisable
composer remove aimanecouissi/module-admin-grid-inline-editing-disable
bin/magento setup:upgrade
bin/magento cache:flush
```

## Changelog

See [CHANGELOG](CHANGELOG.md) for all recent changes.

## License

[MIT](LICENSE)
