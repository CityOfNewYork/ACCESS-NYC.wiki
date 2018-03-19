There are a few ways of managing plugins. When they are added or updated they should always be committed to the repository so ACCESS NYC can be deployed as a complete package.

## Managing Plugins via Composer
Some plugins used by ACCESS NYC can be managed via [Composer](https://getcomposer.org). You must have Composer installed in order to update or add plugins this way. You can install Composer with Homebrew (`brew install composer`). 

[Look at the root `composer.json` package](https://github.com/CityOfNewYork/ACCESS-NYC/blob/master/composer.json) too see which plugins can be managed by Composer. Dependencies specific to the WordPress framework can be installed either from [WordPress Packagist](https://wpackagist.org/) or from Packagist via the [Composer Libray Installer](https://github.com/composer/installers).

Packages that are stored in the `/vendor` directory not committed to the repository. When you install the application you will need to run `composer install` to get these packages. [See the full Composer documentation for usage details](https://getcomposer.org/doc/01-basic-usage.md).

To update a single plugin run `composer update vendor/package:*.*.*`. In most cases, the vendor is `wpackagist-plugin` and the package is the directory of the plugin. `*.*.*` refers the semantic version you are updating to. For example;

```
composer update wpackagist-plugin/acf-to-rest-api:3.1.0
```
... will update the _ACF to Rest API_ plugin to version 3.1.0.

Updating plugins individually is recommended when testing for compatibility. However, to update all of the packages, run `composer update`.

## Managing Plugins via the WordPress Admin
Currently, not all plugins can be managed by Composer. This is usually due to the fact that a plugin may require a license or it isn't available on GitHub. These plugins must be updated by either downloading from the [WordPress Plugins Page](https://wordpress.org/plugins/) and adding directly to the `wp-content/plugins` directory or logging into the `WordPress Admin` and updating via the `/wp-admin/plugins` page.