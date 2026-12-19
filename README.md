# Leggerio for Magento 2

[Leggerio](https://leggerio.com) makes Magento 2 pages load faster. The service optimises the shop's pages and the
shop serves the optimised copies from its own domain. No DNS, CDN or theme change is needed. You need a Leggerio
subscription: the extensions are free, the service is paid.

This package (`duolabs/leggerio`) installs the three Magento extensions in one step. `DuoLabs_Base` is always
installed: every Duo Labs module needs it.

| Package | Module | What it does |
|---|---|---|
| [duolabs/module-base](https://github.com/duolabs-eu/magento2-module-base) | `DuoLabs_Base` | The Duo Labs admin menu, the list of installed Duo Labs extensions with available updates |
| [duolabs/module-leggerio-connector](https://github.com/duolabs-eu/magento2-module-leggerio-connector) | `DuoLabs_LeggerioConnector` | Connects the shop to the service and serves the optimised pages |
| [duolabs/module-leggerio-reports](https://github.com/duolabs-eu/magento2-module-leggerio-reports) | `DuoLabs_LeggerioReports` | The Page Speed report in the Magento admin |

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 to 2.4.9
- PHP 8.1 to 8.5 with the `sodium` extension (bundled with PHP)
- Full page cache enabled, Magento cron running

## Install

```bash
composer require duolabs/leggerio
bin/magento module:enable DuoLabs_Base DuoLabs_LeggerioConnector DuoLabs_LeggerioReports
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento setup:static-content:deploy   # production mode only
bin/magento cache:enable greenlight_pages
bin/magento cache:flush
```

Update: `composer update "duolabs/*"`, then the same `setup:upgrade`, `setup:di:compile`, `setup:static-content:deploy`
and `cache:flush`.

If Composer cannot find the package, add the repositories by hand and run `composer require` again:

```bash
composer config repositories.duolabs-leggerio vcs https://github.com/duolabs-eu/leggerio
composer config repositories.duolabs-base vcs https://github.com/duolabs-eu/magento2-module-base
composer config repositories.duolabs-leggerio-connector vcs https://github.com/duolabs-eu/magento2-module-leggerio-connector
composer config repositories.duolabs-leggerio-reports vcs https://github.com/duolabs-eu/magento2-module-leggerio-reports
```

Without Composer, download the zip of each module from its Releases page and unpack them in this order:

1. `DuoLabs_Base` (always, every Duo Labs module needs it) into `app/code/DuoLabs/Base`;
2. `DuoLabs_LeggerioConnector` into `app/code/DuoLabs/LeggerioConnector`;
3. `DuoLabs_LeggerioReports` into `app/code/DuoLabs/LeggerioReports`.

Then run the `bin/magento` commands above, from `module:enable` on.

Finally, connect the shop to your Leggerio account: [installation guide](https://leggerio.com/docs/install).

## Licence

Free to use under the [Duo Labs extension licence](LICENSE) (also at https://leggerio.com/extension-license). The
Leggerio service itself is a paid subscription under the Leggerio Terms of Service.

## Support

Documentation: https://leggerio.com/docs. Questions: info@duolabs.eu.
