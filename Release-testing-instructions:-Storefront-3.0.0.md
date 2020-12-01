Storefront 3.0.0 is a maintenance release. It focuses mostly on the internal repository cleanup and the node packages updates. One small missing link text enhancement was done, that would improve styling options on Handheld links.

Changelog:
* Enhancements:
  * Missing link text on cart button in handheld footer bar [#1205](https://github.com/woocommerce/storefront/issues/1205)
* Dev Update various dependencies, including major updates:
  * Update dependency @wordpress/env to v2 [#1459](https://github.com/woocommerce/storefront/pull/1459)
  * Update dependency autoprefixer to v10.0.4 [#1548](https://github.com/woocommerce/storefront/pull/1548)
  * Update dependency puppeteer to v5 [#1410](https://github.com/woocommerce/storefront/pull/1410)
  * Update dependency grunt-contrib-uglify to v5 [#1426](https://github.com/woocommerce/storefront/pull/1426)
  * Update dependency bourbon to v7 [#1388](https://github.com/woocommerce/storefront/pull/1388)

### Setting up Storefront

To test 3.0.0, you will need a site running preferably the latest WooCommerce.

Install and activate the Storefront theme on your test site. 

1. Download [Storefront 3.0.0 RC 1 from GitHub here](https://github.com/woocommerce/storefront/releases/download/version%2F3.0.0-rc1/storefront.zip). 
2. In your site's admin, click `Appearance > Themes`.
3. Click the `Add New` button.
4. Click the `Upload Theme` button, select the Storefront zip file you just downloaded, and follow the prompts to install and activate.

- In `Appearance > Themes`, Storefront 3.0.0 should be installed and selected as the active theme.
- In `Plugins`, WooCommerce should be installed and activated.

Refer to [documentation for more detailed information about setting up Storefront](https://docs.woocommerce.com/document/installation-configuration/). Complete the `Installation` and `Storefront and WooCommerce` sections.

***

There are no testing instructions specific to this release. To test for regressions please refer to [Testing Storefront: flows and features](https://github.com/woocommerce/storefront/wiki/Testing-Storefront:-flows-and-features).
