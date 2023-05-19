### Edit, reply and author icons are now displayed in comment list form. ([#2066](https://github.com/woocommerce/storefront/pull/2066))

<!-- If your change has a visual component, add a screenshot here. A "before" screenshot would also be helpful. -->

<table>
<tr>
	<td> Before
	<td> After
<tr>
	<td> <img src="https://user-images.githubusercontent.com/5423135/200507794-5b187f09-46f9-4fe5-b796-4455e194b191.png" />
	<td> <img src="https://user-images.githubusercontent.com/5423135/200507520-a221dfb5-d657-4eaf-8006-deed0a7ae3de.png">

</table>

<!-- Add detailed instructions for how to test that this PR fixes the issue, and confirm that it doesn't break any other features :) -->

1. Check and build this PR.
2. Add `All Products` block to the page.
3. See the color of add to cart button look as expected.
4. Save the page, see the style of the button look the same between editor and front end.
5. Use Customizer to change the text and background color of the button.
6. See the color apply to both front end and editor.

### Stop theme defaults from overriding the Featured Item blocks text color ([#2039](https://github.com/woocommerce/storefront/pull/2039))

| Before | After |
| ------ | ----- |
|  ![Screen Shot 2022-09-06 at 10 14 27 PM](https://user-images.githubusercontent.com/481776/188970489-5699091e-9424-4f14-9e32-7b14b39501cf.png)  |   ![Screen Shot 2022-09-06 at 10 33 36 PM](https://user-images.githubusercontent.com/481776/188970565-69c2ef2d-0749-46ac-871b-889976907893.png)  |


<!-- Add detailed instructions for how to test that this PR fixes the issue, and confirm that it doesn't break any other features :) -->

1. Activate the Storefront theme.
2. Add the Featured Product block to a page.
3. Select a product.
4. Confirm that the default color of the text inside is white (as seen in _after_ screenshot above).
5. Change the color using the picker to a custom one (not included in the default palette).
6. The color of the text should change.
7. Repeat steps 2–6 with the Featured Category block.