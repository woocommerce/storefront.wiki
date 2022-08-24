### Remove styling from No Products filter results ([#2027](https://github.com/woocommerce/storefront/pull/2027))
1. With the Storefront theme active, go to your site's Store page (displaying the WooCommerce Product Catalog) and add some filter blocks (e.g., Filter Products by Price, Filter Products by Attribute, etc.). You can add this directly on the page or in a widget area.
2. View the frontend and set your filters to where no products will match and be displayed.
3. Confirm the styling of the "No products found matching your selection." message does not have the general info styling from the theme (see screenshot below).

![No products found message](https://user-images.githubusercontent.com/481776/184220090-ed30bdfe-c7c4-4240-b027-725fe2aff24a.png)

**Important Note:** This requires WooCommerce v7.0 or greater. You can still confirm the expected styling on an earlier release by adding the `woocommerce-no-products-found` class to the `p` element with the class `woocommerce-info`.

![No products found element class](https://user-images.githubusercontent.com/481776/185232649-67c80922-d0ab-40bc-b33e-ec2333c2557c.png)