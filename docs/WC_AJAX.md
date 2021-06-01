
# WC_AJAX
___
WC_Ajax class.


## Synopsis
___

```php
class WC_AJAX {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public add_ajax_events (  ) { }
  public add_attribute (  ) { }
  public add_coupon_discount (  ) { }
  public add_new_attribute (  ) { }
  public add_order_fee (  ) { }
  public add_order_item (  ) { }
  public add_order_note (  ) { }
  public add_order_shipping (  ) { }
  public add_order_tax (  ) { }
  public add_to_cart (  ) { }
  public add_variation (  ) { }
  public apply_coupon (  ) { }
  public bulk_edit_variations (  ) { }
  public calc_line_taxes (  ) { }
  public checkout (  ) { }
  public define_ajax (  ) { }
  public delete_order_note (  ) { }
  public delete_refund (  ) { }
  public do_wc_ajax (  ) { }
  public feature_product (  ) { }
  public get_cart_totals (  ) { }
  public get_customer_details (  ) { }
  public get_customer_location (  ) { }
  public get_endpoint ( string $request = '' ) : string { }
  public get_order_details (  ) { }
  public get_refreshed_fragments (  ) { }
  public get_variation (  ) { }
  public grant_access_to_download (  ) { }
  public init (  ) { }
  public json_search_categories (  ) { }
  public json_search_customers (  ) { }
  public json_search_downloadable_products_and_variations (  ) { }
  public json_search_products ( string $term = '', bool $include_variations = FALSE ) { }
  public json_search_products_and_variations (  ) { }
  public link_all_variations (  ) { }
  public load_order_items (  ) { }
  public load_variations (  ) { }
  public mark_order_status (  ) { }
  public product_ordering (  ) { }
  public rated (  ) { }
  public refund_line_items (  ) { }
  public remove_coupon (  ) { }
  public remove_from_cart (  ) { }
  public remove_order_coupon (  ) { }
  public remove_order_item (  ) { }
  public remove_order_tax (  ) { }
  public remove_variations (  ) { }
  public revoke_access_to_download (  ) { }
  public save_attributes (  ) { }
  public save_order_items (  ) { }
  public save_variations (  ) { }
  public shipping_classes_save_changes (  ) { }
  public shipping_zone_add_method (  ) { }
  public shipping_zone_methods_save_changes (  ) { }
  public shipping_zone_methods_save_settings (  ) { }
  public shipping_zones_save_changes (  ) { }
  public tax_rates_save_changes (  ) { }
  public term_ordering (  ) { }
  public toggle_gateway_enabled (  ) { }
  public update_api_key (  ) { }
  public update_order_review (  ) { }
  public update_shipping_method (  ) { }

}  
```



## Table of Contents
___
### Methods
___
* [add_ajax_events](WC_AJAX~add_ajax_events) - Hook in methods - uses WordPress ajax handlers (admin-ajax).
* [add_attribute](WC_AJAX~add_attribute) - Add an attribute row.
* [add_coupon_discount](WC_AJAX~add_coupon_discount) - Add order discount via ajax.
* [add_new_attribute](WC_AJAX~add_new_attribute) - Add a new attribute via ajax function.
* [add_order_fee](WC_AJAX~add_order_fee) - Add order fee via ajax.
* [add_order_item](WC_AJAX~add_order_item) - Add order item via ajax.
* [add_order_note](WC_AJAX~add_order_note) - Add order note via ajax.
* [add_order_shipping](WC_AJAX~add_order_shipping) - Add order shipping cost via ajax.
* [add_order_tax](WC_AJAX~add_order_tax) - Add order tax column via ajax.
* [add_to_cart](WC_AJAX~add_to_cart) - AJAX add to cart.
* [add_variation](WC_AJAX~add_variation) - Add variation via ajax function.
* [apply_coupon](WC_AJAX~apply_coupon) - AJAX apply coupon on checkout page.
* [bulk_edit_variations](WC_AJAX~bulk_edit_variations) - Bulk edit variations via AJAX.
* [calc_line_taxes](WC_AJAX~calc_line_taxes) - Calc line tax.
* [checkout](WC_AJAX~checkout) - Process ajax checkout form.
* [define_ajax](WC_AJAX~define_ajax) - Set WC AJAX constant and headers.
* [delete_order_note](WC_AJAX~delete_order_note) - Delete order note via ajax.
* [delete_refund](WC_AJAX~delete_refund) - Delete a refund.
* [do_wc_ajax](WC_AJAX~do_wc_ajax) - Check for WC Ajax request and fire action.
* [feature_product](WC_AJAX~feature_product) - Toggle Featured status of a product from admin.
* [get_cart_totals](WC_AJAX~get_cart_totals) - AJAX receive updated cart_totals div.
* [get_customer_details](WC_AJAX~get_customer_details) - Get customer details via ajax.
* [get_customer_location](WC_AJAX~get_customer_location) - Locate user via AJAX.
* [get_endpoint](WC_AJAX~get_endpoint) - Get WC Ajax Endpoint.
* [get_order_details](WC_AJAX~get_order_details) - Get order details.
* [get_refreshed_fragments](WC_AJAX~get_refreshed_fragments) - Get a refreshed cart fragment, including the mini cart HTML.
* [get_variation](WC_AJAX~get_variation) - Get a matching variation based on posted attributes.
* [grant_access_to_download](WC_AJAX~grant_access_to_download) - Grant download permissions via ajax function.
* [init](WC_AJAX~init) - Hook in ajax handlers.
* [json_search_categories](WC_AJAX~json_search_categories) - Search for categories and return json.
* [json_search_customers](WC_AJAX~json_search_customers) - Search for customers and return json.
* [json_search_downloadable_products_and_variations](WC_AJAX~json_search_downloadable_products_and_variations) - Search for downloadable product variations and return json.
* [json_search_products](WC_AJAX~json_search_products) - Search for products and echo json.
* [json_search_products_and_variations](WC_AJAX~json_search_products_and_variations) - Search for product variations and return json.
* [link_all_variations](WC_AJAX~link_all_variations) - Link all variations via ajax function.
* [load_order_items](WC_AJAX~load_order_items) - Load order items via ajax.
* [load_variations](WC_AJAX~load_variations) - Load variations via AJAX.
* [mark_order_status](WC_AJAX~mark_order_status) - Mark an order with a status.
* [product_ordering](WC_AJAX~product_ordering) - Ajax request handling for product ordering.
* [rated](WC_AJAX~rated) - Triggered when clicking the rating footer.
* [refund_line_items](WC_AJAX~refund_line_items) - Handle a refund via the edit order screen.
* [remove_coupon](WC_AJAX~remove_coupon) - AJAX remove coupon on cart and checkout page.
* [remove_from_cart](WC_AJAX~remove_from_cart) - AJAX remove from cart.
* [remove_order_coupon](WC_AJAX~remove_order_coupon) - Remove coupon from an order via ajax.
* [remove_order_item](WC_AJAX~remove_order_item) - Remove an order item.
* [remove_order_tax](WC_AJAX~remove_order_tax) - Remove an order tax.
* [remove_variations](WC_AJAX~remove_variations) - Delete variations via ajax function.
* [revoke_access_to_download](WC_AJAX~revoke_access_to_download) - Delete download permissions via ajax function.
* [save_attributes](WC_AJAX~save_attributes) - Save attributes via ajax.
* [save_order_items](WC_AJAX~save_order_items) - Save order items via ajax.
* [save_variations](WC_AJAX~save_variations) - Save variations via AJAX.
* [shipping_classes_save_changes](WC_AJAX~shipping_classes_save_changes) - Handle submissions from assets/js/wc-shipping-classes.js Backbone model.
* [shipping_zone_add_method](WC_AJAX~shipping_zone_add_method) - Handle submissions from assets/js/wc-shipping-zone-methods.js Backbone model.
* [shipping_zone_methods_save_changes](WC_AJAX~shipping_zone_methods_save_changes) - Handle submissions from assets/js/wc-shipping-zone-methods.js Backbone model.
* [shipping_zone_methods_save_settings](WC_AJAX~shipping_zone_methods_save_settings) - Save method settings
* [shipping_zones_save_changes](WC_AJAX~shipping_zones_save_changes) - Handle submissions from assets/js/wc-shipping-zones.js Backbone model.
* [tax_rates_save_changes](WC_AJAX~tax_rates_save_changes) - Handle submissions from assets/js/settings-views-html-settings-tax.js Backbone model.
* [term_ordering](WC_AJAX~term_ordering) - Ajax request handling for categories ordering.
* [toggle_gateway_enabled](WC_AJAX~toggle_gateway_enabled) - Toggle payment gateway on or off via AJAX.
* [update_api_key](WC_AJAX~update_api_key) - Create/Update API key.
* [update_order_review](WC_AJAX~update_order_review) - AJAX update order review on checkout.
* [update_shipping_method](WC_AJAX~update_shipping_method) - AJAX update shipping method on cart page.



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)