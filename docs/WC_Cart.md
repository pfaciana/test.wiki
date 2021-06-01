
# WC_Cart
___
WC_Cart class.


## Synopsis
___

```php
class WC_Cart extends WC_Legacy_Cart {

  /* No Public Constants */

  /* Public Properties */
  public array $applied_coupons = [];
  public array $cart_contents = [];
  public array $removed_cart_contents = [];
  public string $tax_display_cart = 'incl';

  /* Public Methods */
  public __clone (  ) { }
  public __construct (  ) { }
  public add_fee ( string $name, float $amount, bool $taxable = FALSE, string $tax_class = '' ) { }
  public add_to_cart ( int $product_id = 0, int $quantity = 1, int $variation_id = 0, array $variation = [], array $cart_item_data = [] ) : string|bool { }
  public apply_coupon ( string $coupon_code ) : bool { }
  public calculate_fees (  ) { }
  public calculate_shipping (  ) { }
  public calculate_totals (  ) { }
  public check_cart_coupons (  ) { }
  public check_cart_item_stock (  ) : bool|WP_Error { }
  public check_cart_item_validity (  ) : bool|WP_Error { }
  public check_cart_items (  ) { }
  public check_customer_coupons ( array $posted ) { }
  public display_prices_including_tax (  ) : bool { }
  public empty_cart ( bool $clear_persistent_cart = TRUE ) { }
  public fees_api (  ) : WC_Cart_Fees { }
  public find_product_in_cart ( mixed $cart_id = FALSE ) : string { }
  public generate_cart_id ( int $product_id, int $variation_id = 0, array $variation = [], array $cart_item_data = [] ) : string { }
  public get_applied_coupons (  ) : array { }
  public get_cart (  ) : array { }
  public get_cart_contents (  ) : array { }
  public get_cart_contents_count (  ) : int { }
  public get_cart_contents_tax (  ) : float { }
  public get_cart_contents_taxes (  ) { }
  public get_cart_contents_total (  ) : float { }
  public get_cart_contents_weight (  ) : int { }
  public get_cart_item ( string $item_key ) : array { }
  public get_cart_item_quantities (  ) : array { }
  public get_cart_item_tax_classes (  ) : array { }
  public get_cart_item_tax_classes_for_shipping (  ) : array { }
  public get_cart_shipping_total (  ) : string { }
  public get_cart_subtotal ( bool $compound = FALSE ) : string { }
  public get_cart_tax (  ) : string { }
  public get_cart_total (  ) : string { }
  public get_coupon_discount_amount ( string $code, bool $ex_tax = TRUE ) : float { }
  public get_coupon_discount_tax_amount ( string $code ) : float { }
  public get_coupon_discount_tax_totals (  ) : array { }
  public get_coupon_discount_totals (  ) : array { }
  public get_coupons ( null $deprecated = NULL ) : array { }
  public get_cross_sells (  ) : array { }
  public get_customer (  ) : WC_Customer { }
  public get_discount_tax (  ) : float { }
  public get_discount_total (  ) : float { }
  public get_displayed_subtotal (  ) : string { }
  public get_fee_tax (  ) : float { }
  public get_fee_taxes (  ) { }
  public get_fee_total (  ) : float { }
  public get_fees (  ) : array { }
  public get_item_data ( array $cart_item, bool $flat = FALSE ) : string { }
  public get_product_price ( WC_Product $product ) : string { }
  public get_product_subtotal ( WC_Product $product, int $quantity ) : string { }
  public get_remove_url ( string $cart_item_key ) : string { }
  public get_removed_cart_contents (  ) : array { }
  public get_shipping_packages (  ) : array { }
  public get_shipping_tax (  ) : float { }
  public get_shipping_tax_amount ( string $tax_rate_id ) : float { }
  public get_shipping_taxes (  ) { }
  public get_shipping_total (  ) : float { }
  public get_subtotal (  ) : float { }
  public get_subtotal_tax (  ) : float { }
  public get_tax_amount ( string $tax_rate_id ) : float { }
  public get_tax_totals (  ) : array { }
  public get_taxes (  ) : array { }
  public get_taxes_total ( bool $compound = TRUE, bool $display = TRUE ) : float { }
  public get_total ( string $context = 'view' ) : float { }
  public get_total_discount (  ) : mixed { }
  public get_total_ex_tax (  ) : string { }
  public get_total_tax (  ) : float { }
  public get_totals (  ) : array { }
  public get_undo_url ( string $cart_item_key ) : string { }
  public has_discount ( string $coupon_code = '' ) : bool { }
  public is_coupon_emails_allowed ( array $check_emails, array $restrictions ) : bool { }
  public is_empty (  ) : bool { }
  public needs_payment (  ) : bool { }
  public needs_shipping (  ) : bool { }
  public needs_shipping_address (  ) : bool { }
  public remove_cart_item ( string $cart_item_key ) : bool { }
  public remove_coupon ( string $coupon_code ) : bool { }
  public remove_coupons ( null $deprecated = NULL ) { }
  public restore_cart_item ( string $cart_item_key ) : bool { }
  public set_applied_coupons ( array $value = [] ) { }
  public set_cart_contents ( array $value ) { }
  public set_cart_contents_tax ( string $value ) { }
  public set_cart_contents_taxes ( array $value ) { }
  public set_cart_contents_total ( string $value ) { }
  public set_coupon_discount_tax_totals ( array $value = [] ) { }
  public set_coupon_discount_totals ( array $value = [] ) { }
  public set_discount_tax ( string $value ) { }
  public set_discount_total ( string $value ) { }
  public set_fee_tax ( string $value ) { }
  public set_fee_taxes ( array $value ) { }
  public set_fee_total ( string $value ) { }
  public set_quantity ( string $cart_item_key, int $quantity = 1, bool $refresh_totals = TRUE ) : bool { }
  public set_removed_cart_contents ( array $value = [] ) { }
  public set_shipping_tax ( string $value ) { }
  public set_shipping_taxes ( array $value ) { }
  public set_shipping_total ( string $value ) { }
  public set_subtotal ( string $value ) { }
  public set_subtotal_tax ( string $value ) { }
  public set_total ( string $value ) { }
  public set_total_tax ( string $value ) { }
  public set_totals ( array $value = [] ) { }
  public show_shipping (  ) : bool { }

}  
```



## Table of Contents
___
### Properties
___
* [applied_coupons](WC_Cart~$applied_coupons) - Contains an array of coupon codes applied to the cart.
* [cart_contents](WC_Cart~$cart_contents) - Contains an array of cart items.
* [removed_cart_contents](WC_Cart~$removed_cart_contents) - Contains an array of removed cart items so we can restore them if needed.
* [tax_display_cart](WC_Cart~$tax_display_cart) - Are prices in the cart displayed inc or excl tax?

### Methods
___
* [__clone](WC_Cart~__clone) - When cloning, ensure object properties are handled.
* [__construct](WC_Cart~__construct) - Constructor for the cart class. Loads options and hooks in the init method.
* [add_fee](WC_Cart~add_fee) - Add additional fee to the cart.
* [add_to_cart](WC_Cart~add_to_cart) - Add a product to the cart.
* [apply_coupon](WC_Cart~apply_coupon) - Applies a coupon code passed to the method.
* [calculate_fees](WC_Cart~calculate_fees) - Trigger an action so 3rd parties can add custom fees.
* [calculate_shipping](WC_Cart~calculate_shipping) - Uses the shipping class to calculate shipping then gets the totals when its finished.
* [calculate_totals](WC_Cart~calculate_totals) - Calculate totals for the items in the cart.
* [check_cart_coupons](WC_Cart~check_cart_coupons) - Check cart coupons for errors.
* [check_cart_item_stock](WC_Cart~check_cart_item_stock) - Looks through the cart to check each item is in stock. If not, add an error.
* [check_cart_item_validity](WC_Cart~check_cart_item_validity) - Looks through cart items and checks the posts are not trashed or deleted.
* [check_cart_items](WC_Cart~check_cart_items) - Check all cart items for errors.
* [check_customer_coupons](WC_Cart~check_customer_coupons) - Check for user coupons (now that we have billing email). If a coupon is invalid, add an error.
* [display_prices_including_tax](WC_Cart~display_prices_including_tax) - Return whether or not the cart is displaying prices including tax, rather than excluding tax.
* [empty_cart](WC_Cart~empty_cart) - Empties the cart and optionally the persistent cart too.
* [fees_api](WC_Cart~fees_api) - Return reference to fees API.
* [find_product_in_cart](WC_Cart~find_product_in_cart) - Check if product is in the cart and return cart item key.
* [generate_cart_id](WC_Cart~generate_cart_id) - Generate a unique ID for the cart item being added.
* [get_applied_coupons](WC_Cart~get_applied_coupons) - Gets the array of applied coupon codes.
* [get_cart](WC_Cart~get_cart) - Returns the contents of the cart in an array.
* [get_cart_contents](WC_Cart~get_cart_contents) - Gets cart contents.
* [get_cart_contents_count](WC_Cart~get_cart_contents_count) - Get number of items in the cart.
* [get_cart_contents_tax](WC_Cart~get_cart_contents_tax) - Gets cart tax amount.
* [get_cart_contents_taxes](WC_Cart~get_cart_contents_taxes) - Get taxes.
* [get_cart_contents_total](WC_Cart~get_cart_contents_total) - Gets cart total. This is the total of items in the cart, but after discounts. Subtotal is before discounts.
* [get_cart_contents_weight](WC_Cart~get_cart_contents_weight) - Get weight of items in the cart.
* [get_cart_item](WC_Cart~get_cart_item) - Returns a specific item in the cart.
* [get_cart_item_quantities](WC_Cart~get_cart_item_quantities) - Get cart items quantities - merged so we can do accurate stock checks on items across multiple lines.
* [get_cart_item_tax_classes](WC_Cart~get_cart_item_tax_classes) - Get all tax classes for items in the cart.
* [get_cart_item_tax_classes_for_shipping](WC_Cart~get_cart_item_tax_classes_for_shipping) - Get all tax classes for shipping based on the items in the cart.
* [get_cart_shipping_total](WC_Cart~get_cart_shipping_total) - Gets the shipping total (after calculation).
* [get_cart_subtotal](WC_Cart~get_cart_subtotal) - Gets the sub total (after calculation).
* [get_cart_tax](WC_Cart~get_cart_tax) - Gets the cart tax (after calculation).
* [get_cart_total](WC_Cart~get_cart_total) - Gets the cart contents total (after calculation).
* [get_coupon_discount_amount](WC_Cart~get_coupon_discount_amount) - Get the discount amount for a used coupon.
* [get_coupon_discount_tax_amount](WC_Cart~get_coupon_discount_tax_amount) - Get the discount tax amount for a used coupon (for tax inclusive prices).
* [get_coupon_discount_tax_totals](WC_Cart~get_coupon_discount_tax_totals) - Return all calculated coupon tax totals.
* [get_coupon_discount_totals](WC_Cart~get_coupon_discount_totals) - Return all calculated coupon totals.
* [get_coupons](WC_Cart~get_coupons) - Get array of applied coupon objects and codes.
* [get_cross_sells](WC_Cart~get_cross_sells) - Gets cross sells based on the items in the cart.
* [get_customer](WC_Cart~get_customer) - Get cart's owner.
* [get_discount_tax](WC_Cart~get_discount_tax) - Get discount_tax.
* [get_discount_total](WC_Cart~get_discount_total) - Get discount_total.
* [get_displayed_subtotal](WC_Cart~get_displayed_subtotal) - Determines the value that the customer spent and the subtotal displayed, used for things like coupon validation.
* [get_fee_tax](WC_Cart~get_fee_tax) - Get total fee tax amount.
* [get_fee_taxes](WC_Cart~get_fee_taxes) - Get taxes.
* [get_fee_total](WC_Cart~get_fee_total) - Get total fee amount.
* [get_fees](WC_Cart~get_fees) - Return all added fees from the Fees API.
* [get_item_data](WC_Cart~get_item_data) - Gets and formats a list of cart item data + variations for display on the frontend.
* [get_product_price](WC_Cart~get_product_price) - Get the product row price per item.
* [get_product_subtotal](WC_Cart~get_product_subtotal) - Get the product row subtotal.
* [get_remove_url](WC_Cart~get_remove_url) - Gets the url to remove an item from the cart.
* [get_removed_cart_contents](WC_Cart~get_removed_cart_contents) - Return items removed from the cart.
* [get_shipping_packages](WC_Cart~get_shipping_packages) - Get packages to calculate shipping for.
* [get_shipping_tax](WC_Cart~get_shipping_tax) - Get shipping_tax.
* [get_shipping_tax_amount](WC_Cart~get_shipping_tax_amount) - Get a tax amount.
* [get_shipping_taxes](WC_Cart~get_shipping_taxes) - Get taxes.
* [get_shipping_total](WC_Cart~get_shipping_total) - Get shipping_total.
* [get_subtotal](WC_Cart~get_subtotal) - Get subtotal.
* [get_subtotal_tax](WC_Cart~get_subtotal_tax) - Get subtotal.
* [get_tax_amount](WC_Cart~get_tax_amount) - Get a tax amount.
* [get_tax_totals](WC_Cart~get_tax_totals) - Get taxes, merged by code, formatted ready for output.
* [get_taxes](WC_Cart~get_taxes) - Returns the cart and shipping taxes, merged.
* [get_taxes_total](WC_Cart~get_taxes_total) - Get tax row amounts with or without compound taxes includes.
* [get_total](WC_Cart~get_total) - Gets cart total after calculation.
* [get_total_discount](WC_Cart~get_total_discount) - Gets the total discount amount.
* [get_total_ex_tax](WC_Cart~get_total_ex_tax) - Gets the total excluding taxes.
* [get_total_tax](WC_Cart~get_total_tax) - Get total tax amount.
* [get_totals](WC_Cart~get_totals) - Return all calculated totals.
* [get_undo_url](WC_Cart~get_undo_url) - Gets the url to re-add an item into the cart.
* [has_discount](WC_Cart~has_discount) - Returns whether or not a discount has been applied.
* [is_coupon_emails_allowed](WC_Cart~is_coupon_emails_allowed) - Checks if the given email address(es) matches the ones specified on the coupon.
* [is_empty](WC_Cart~is_empty) - Checks if the cart is empty.
* [needs_payment](WC_Cart~needs_payment) - Looks at the totals to see if payment is actually required.
* [needs_shipping](WC_Cart~needs_shipping) - Looks through the cart to see if shipping is actually required.
* [needs_shipping_address](WC_Cart~needs_shipping_address) - Should the shipping address form be shown.
* [remove_cart_item](WC_Cart~remove_cart_item) - Remove a cart item.
* [remove_coupon](WC_Cart~remove_coupon) - Remove a single coupon by code.
* [remove_coupons](WC_Cart~remove_coupons) - Remove coupons from the cart of a defined type. Type 1 is before tax, type 2 is after tax.
* [restore_cart_item](WC_Cart~restore_cart_item) - Restore a cart item.
* [set_applied_coupons](WC_Cart~set_applied_coupons) - Sets the array of applied coupon codes.
* [set_cart_contents](WC_Cart~set_cart_contents) - Sets the contents of the cart.
* [set_cart_contents_tax](WC_Cart~set_cart_contents_tax) - Set cart tax amount.
* [set_cart_contents_taxes](WC_Cart~set_cart_contents_taxes) - Set taxes.
* [set_cart_contents_total](WC_Cart~set_cart_contents_total) - Set cart_contents_total.
* [set_coupon_discount_tax_totals](WC_Cart~set_coupon_discount_tax_totals) - Sets the array of calculated coupon tax totals.
* [set_coupon_discount_totals](WC_Cart~set_coupon_discount_totals) - Sets the array of calculated coupon totals.
* [set_discount_tax](WC_Cart~set_discount_tax) - Set discount_tax.
* [set_discount_total](WC_Cart~set_discount_total) - Set discount_total.
* [set_fee_tax](WC_Cart~set_fee_tax) - Set fee tax.
* [set_fee_taxes](WC_Cart~set_fee_taxes) - Set taxes.
* [set_fee_total](WC_Cart~set_fee_total) - Set fee amount.
* [set_quantity](WC_Cart~set_quantity) - Set the quantity for an item in the cart.
* [set_removed_cart_contents](WC_Cart~set_removed_cart_contents) - Set items removed from the cart.
* [set_shipping_tax](WC_Cart~set_shipping_tax) - Set shipping_tax.
* [set_shipping_taxes](WC_Cart~set_shipping_taxes) - Set taxes.
* [set_shipping_total](WC_Cart~set_shipping_total) - Set shipping_total.
* [set_subtotal](WC_Cart~set_subtotal) - Set subtotal.
* [set_subtotal_tax](WC_Cart~set_subtotal_tax) - Set subtotal.
* [set_total](WC_Cart~set_total) - Set cart total.
* [set_total_tax](WC_Cart~set_total_tax) - Set total tax amount.
* [set_totals](WC_Cart~set_totals) - Set all calculated totals.
* [show_shipping](WC_Cart~show_shipping) - Sees if the customer has entered enough data to calc the shipping yet.



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)