### Fix escape function in comments template [#1587](https://github.com/woocommerce/storefront/pull/1587)
1. Go to _Settings > Discussion_ and set the option _Break comments into pages with_ to 5.
2. Add 6 comments to a post.
3. Verify the aria-label of #comment-nav-below has text.

### Fix missing icons [#1588](https://github.com/woocommerce/storefront/pull/1588)
This PR fixes multiple bugs:
- Bug [#1586](https://github.com/woocommerce/storefront/pull/1586) First test:
1. Verify stars in rated products are correctly displayed in PHP-based grid blocks (ie: Products by Category), All Products block and Review blocks.

![imatge](https://user-images.githubusercontent.com/3616980/104724627-3b9b9c80-5731-11eb-88d1-ae756f2441fe.png)

- Bug [#1586](https://github.com/woocommerce/storefront/pull/1586) Second test:
1. Force WC to show an error, you can do that in the Checkout block submitting the form with an empty address.
2. Verify the icon in the notice is displayed.

![imatge](https://user-images.githubusercontent.com/3616980/104724887-9af9ac80-5731-11eb-88d3-046a3306d754.png)

- Bug [#1519](https://github.com/woocommerce/storefront/pull/1519)

1. Rename your `/wp-content/plugins/` folder to `/wp-content/modules/`.
2. Add these lines to `wp-config.php`:
```PHP
define( 'WP_PLUGIN_DIR', dirname(__FILE__) . '/wp-content/modules' );
define( 'WP_PLUGIN_URL', 'https://{yoursite.com}/wp-content/modules' );
```
3. Verify icons are displayed across the store.



