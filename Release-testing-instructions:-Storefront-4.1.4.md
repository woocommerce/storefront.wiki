### Updates Storefront Credit in the footer for SEO. ([#2027](https://github.com/woocommerce/storefront/pull/2096))

Adds `nofollow` rel attribute to footer credit links.

<!-- Reference any related issues or PRs here -->

<!-- Explain your fix - how it addresses the problem, what else might be affected, any risks etc. -->
This fix adds a nofollow value to the existing rel attribute, changing the output to be `"noreferrer nofollow"` instead of just `"noreferrer"`

<!-- Don't forget to update the title with something descriptive. -->

### Screenshots
<!-- If your change has a visual component, add a screenshot here. A "before" screenshot would also be helpful. -->
Before:

<img width="1119" alt="Screenshot 2023-05-10 at 22 16 10" src="https://github.com/woocommerce/storefront/assets/937325/38ab54d5-8b4d-4dff-8eee-fd99cf9098e2">

After:

<img width="1106" alt="Screenshot 2023-05-10 at 22 23 01" src="https://github.com/woocommerce/storefront/assets/937325/ad3723fb-1296-4695-b2a3-0c0d64e9d637">

### How to test the changes in this Pull Request:
<!-- Add detailed instructions for how to test that this PR fixes the issue, and confirm that it doesn't break any other features :) -->

1. Install and activate Storefront.
2. Navigate to the homepage and inspect the markup of the footer credits.
3. The rel attribute should show the correct values of "noreferrer nofollow"

