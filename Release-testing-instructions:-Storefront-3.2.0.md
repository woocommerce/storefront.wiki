### Testing instructions

#### Remove custom WooCommerce font usage ([#1574](https://github.com/woocommerce/storefront/pull/1574))

1. Check a product page; confirm star ratings are displayed correctly, and the rating form is still functional
2. Go to a product with no reviews, an empty cart, or trigger an error notice and confirm the "notice" icon is displayed as pictured above.

![Screenshot 2021-01-06 at 16 10 51](https://user-images.githubusercontent.com/90977/103791383-4e7be600-503a-11eb-9a3f-c88434200aee.png)

####  Use proper escape function in comments template ([#1576](https://github.com/woocommerce/storefront/pull/1576))
1. View a blog post that has some comments.
2. Ensure the comment date is displayed and that the `datetime` attribute is set.

To test for regressions please refer to [Testing Storefront: flows and features](https://github.com/woocommerce/storefront/wiki/Testing-Storefront:-flows-and-features).
