
# WC_Order
___
Order Class.

### Description
___

These are regular WooCommerce orders, which extend the abstract order class.

## Synopsis
___

```php
class WC_Order extends WC_Abstract_Order {

  /* Constants */
  None.

  /* Properties */
  None.

  /* Methods */
  public add_order_note ( string $note, int $is_customer_note = 0, bool $added_by_user = FALSE ) : int
  public get_address ( string $type = 'billing' ) : array
  public get_billing_address_1 ( string $context = 'view' ) : string
  public get_billing_address_2 ( string $context = 'view' ) : string
  public get_billing_city ( string $context = 'view' ) : string
  public get_billing_company ( string $context = 'view' ) : string
  public get_billing_country ( string $context = 'view' ) : string
  public get_billing_email ( string $context = 'view' ) : string
  public get_billing_first_name ( string $context = 'view' ) : string
  public get_billing_last_name ( string $context = 'view' ) : string
  public get_billing_phone ( string $context = 'view' ) : string
  public get_billing_postcode ( string $context = 'view' ) : string
  public get_billing_state ( string $context = 'view' ) : string
  public get_cancel_endpoint (  ) : string
  public get_cancel_order_url ( string $redirect = '' ) : string
  public get_cancel_order_url_raw ( string $redirect = '' ) : string
  public get_cart_hash ( string $context = 'view' ) : string
  public get_changes (  )
  public get_checkout_order_received_url (  ) : string
  public get_checkout_payment_url ( bool $on_checkout = FALSE ) : string
  public get_created_via ( string $context = 'view' ) : string
  public get_customer_id ( string $context = 'view' ) : int
  public get_customer_ip_address ( string $context = 'view' ) : string
  public get_customer_note ( string $context = 'view' ) : string
  public get_customer_order_notes (  ) : array
  public get_customer_user_agent ( string $context = 'view' ) : string
  public get_data (  ) : array
  public get_date_completed ( string $context = 'view' ) : WC_DateTime|NULL
  public get_date_paid ( string $context = 'view' ) : WC_DateTime|NULL
  public get_downloadable_items (  ) : array
  public get_edit_order_url (  ) : string
  public get_formatted_billing_address ( string $empty_content = '' ) : string
  public get_formatted_billing_full_name (  ) : string
  public get_formatted_order_total ( string $tax_display = '', bool $display_refunded = TRUE ) : string
  public get_formatted_shipping_address ( string $empty_content = '' ) : string
  public get_formatted_shipping_full_name (  ) : string
  public get_item_count_refunded ( string $item_type = '' ) : string
  public get_order_item_totals ( string $tax_display = '' ) : array
  public get_order_key ( string $context = 'view' ) : string
  public get_order_number (  ) : string
  public get_payment_method ( string $context = 'view' ) : string
  public get_payment_method_title ( string $context = 'view' ) : string
  public get_qty_refunded_for_item ( int $item_id, string $item_type = 'line_item' ) : int
  public get_refunds (  ) : array
  public get_remaining_refund_amount (  ) : string
  public get_remaining_refund_items (  ) : int
  public get_shipping_address_1 ( string $context = 'view' ) : string
  public get_shipping_address_2 ( string $context = 'view' ) : string
  public get_shipping_address_map_url (  ) : string
  public get_shipping_city ( string $context = 'view' ) : string
  public get_shipping_company ( string $context = 'view' ) : string
  public get_shipping_country ( string $context = 'view' ) : string
  public get_shipping_first_name ( string $context = 'view' ) : string
  public get_shipping_last_name ( string $context = 'view' ) : string
  public get_shipping_postcode ( string $context = 'view' ) : string
  public get_shipping_state ( string $context = 'view' ) : string
  public get_tax_refunded_for_item ( int $item_id, int $tax_id, string $item_type = 'line_item' ) : double
  public get_total_qty_refunded ( string $item_type = 'line_item' ) : int
  public get_total_refunded (  ) : string
  public get_total_refunded_for_item ( int $item_id, string $item_type = 'line_item' ) : int
  public get_total_shipping_refunded (  ) : float
  public get_total_tax_refunded (  ) : float
  public get_total_tax_refunded_by_rate_id ( int $rate_id ) : float
  public get_transaction_id ( string $context = 'view' ) : string
  public get_user (  ) : WP_User|false
  public get_user_id ( string $context = 'view' ) : int
  public get_view_order_url (  ) : string
  public has_billing_address (  ) : boolean
  public has_cart_hash ( string $cart_hash = '' ) : bool
  public has_downloadable_item (  ) : bool
  public has_shipping_address (  ) : boolean
  public is_download_permitted (  ) : bool
  public is_editable (  ) : bool
  public is_paid (  ) : bool
  public key_is_valid ( string $key ) : bool
  public maybe_set_date_paid (  )
  public needs_payment (  ) : bool
  public needs_processing (  ) : bool
  public needs_shipping_address (  ) : bool
  public payment_complete ( string $transaction_id = '' ) : bool
  public save (  ) : int
  public set_billing_address_1 ( string $value )
  public set_billing_address_2 ( string $value )
  public set_billing_city ( string $value )
  public set_billing_company ( string $value )
  public set_billing_country ( string $value )
  public set_billing_email ( string $value )
  public set_billing_first_name ( string $value )
  public set_billing_last_name ( string $value )
  public set_billing_phone ( string $value )
  public set_billing_postcode ( string $value )
  public set_billing_state ( string $value )
  public set_cart_hash ( string $value )
  public set_created_via ( string $value )
  public set_customer_id ( int $value )
  public set_customer_ip_address ( string $value )
  public set_customer_note ( string $value )
  public set_customer_user_agent ( string $value )
  public set_date_completed ( string|integer|null $date = NULL )
  public set_date_paid ( string|integer|null $date = NULL )
  public set_order_key ( string $value )
  public set_payment_method ( string $payment_method = '' )
  public set_payment_method_title ( string $value )
  public set_shipping_address_1 ( string $value )
  public set_shipping_address_2 ( string $value )
  public set_shipping_city ( string $value )
  public set_shipping_company ( string $value )
  public set_shipping_country ( string $value )
  public set_shipping_first_name ( string $value )
  public set_shipping_last_name ( string $value )
  public set_shipping_postcode ( string $value )
  public set_shipping_state ( string $value )
  public set_status ( string $new_status, string $note = '', bool $manual_update = FALSE ) : array
  public set_transaction_id ( string $value )
  public update_status ( string $new_status, string $note = '', bool $manual = FALSE ) : bool

}  
```



## Table of Contents
___
### Methods
___
* [add_order_note](WC_Order~add_order_note.md) - Adds a note (comment) to the order. Order must exist.
* [get_address](WC_Order~get_address.md) - Returns the requested address in raw, non-formatted way. Note: Merges raw data with get_prop data so changes are returned too.
* [get_billing_address_1](WC_Order~get_billing_address_1.md) - Get billing address line 1.
* [get_billing_address_2](WC_Order~get_billing_address_2.md) - Get billing address line 2.
* [get_billing_city](WC_Order~get_billing_city.md) - Get billing city.
* [get_billing_company](WC_Order~get_billing_company.md) - Get billing company.
* [get_billing_country](WC_Order~get_billing_country.md) - Get billing country.
* [get_billing_email](WC_Order~get_billing_email.md) - Get billing email.
* [get_billing_first_name](WC_Order~get_billing_first_name.md) - Get billing first name.
* [get_billing_last_name](WC_Order~get_billing_last_name.md) - Get billing last name.
* [get_billing_phone](WC_Order~get_billing_phone.md) - Get billing phone.
* [get_billing_postcode](WC_Order~get_billing_postcode.md) - Get billing postcode.
* [get_billing_state](WC_Order~get_billing_state.md) - Get billing state.
* [get_cancel_endpoint](WC_Order~get_cancel_endpoint.md) - Helper method to return the cancel endpoint.
* [get_cancel_order_url](WC_Order~get_cancel_order_url.md) - Generates a URL so that a customer can cancel their (unpaid - pending) order.
* [get_cancel_order_url_raw](WC_Order~get_cancel_order_url_raw.md) - Generates a raw (unescaped) cancel-order URL for use by payment gateways.
* [get_cart_hash](WC_Order~get_cart_hash.md) - Get cart hash.
* [get_changes](WC_Order~get_changes.md) - Expands the shipping and billing information in the changes array.
* [get_checkout_order_received_url](WC_Order~get_checkout_order_received_url.md) - Generates a URL for the thanks page (order received).
* [get_checkout_payment_url](WC_Order~get_checkout_payment_url.md) - Generates a URL so that a customer can pay for their (unpaid - pending) order. Pass 'true' for the checkout version which doesn't offer gateway choices.
* [get_created_via](WC_Order~get_created_via.md) - Get created via.
* [get_customer_id](WC_Order~get_customer_id.md) - Get customer_id.
* [get_customer_ip_address](WC_Order~get_customer_ip_address.md) - Get customer ip address.
* [get_customer_note](WC_Order~get_customer_note.md) - Get customer note.
* [get_customer_order_notes](WC_Order~get_customer_order_notes.md) - List order notes (public) for the customer.
* [get_customer_user_agent](WC_Order~get_customer_user_agent.md) - Get customer user agent.
* [get_data](WC_Order~get_data.md) - Get all class data in array format.
* [get_date_completed](WC_Order~get_date_completed.md) - Get date completed.
* [get_date_paid](WC_Order~get_date_paid.md) - Get date paid.
* [get_downloadable_items](WC_Order~get_downloadable_items.md) - Get downloads from all line items for this order.
* [get_edit_order_url](WC_Order~get_edit_order_url.md) - Get's the URL to edit the order in the backend.
* [get_formatted_billing_address](WC_Order~get_formatted_billing_address.md) - Get a formatted billing address for the order.
* [get_formatted_billing_full_name](WC_Order~get_formatted_billing_full_name.md) - Get a formatted billing full name.
* [get_formatted_order_total](WC_Order~get_formatted_order_total.md) - Gets order total - formatted for display.
* [get_formatted_shipping_address](WC_Order~get_formatted_shipping_address.md) - Get a formatted shipping address for the order.
* [get_formatted_shipping_full_name](WC_Order~get_formatted_shipping_full_name.md) - Get a formatted shipping full name.
* [get_item_count_refunded](WC_Order~get_item_count_refunded.md) - Gets the count of order items of a certain type that have been refunded.
* [get_order_item_totals](WC_Order~get_order_item_totals.md) - Get totals for display on pages and in emails.
* [get_order_key](WC_Order~get_order_key.md) - Get order key.
* [get_order_number](WC_Order~get_order_number.md) - Gets the order number for display (by default, order ID).
* [get_payment_method](WC_Order~get_payment_method.md) - Get the payment method.
* [get_payment_method_title](WC_Order~get_payment_method_title.md) - Get payment method title.
* [get_qty_refunded_for_item](WC_Order~get_qty_refunded_for_item.md) - Get the refunded amount for a line item.
* [get_refunds](WC_Order~get_refunds.md) - Get order refunds.
* [get_remaining_refund_amount](WC_Order~get_remaining_refund_amount.md) - How much money is left to refund?
* [get_remaining_refund_items](WC_Order~get_remaining_refund_items.md) - How many items are left to refund?
* [get_shipping_address_1](WC_Order~get_shipping_address_1.md) - Get shipping address line 1.
* [get_shipping_address_2](WC_Order~get_shipping_address_2.md) - Get shipping address line 2.
* [get_shipping_address_map_url](WC_Order~get_shipping_address_map_url.md) - Get a formatted shipping address for the order.
* [get_shipping_city](WC_Order~get_shipping_city.md) - Get shipping city.
* [get_shipping_company](WC_Order~get_shipping_company.md) - Get shipping company.
* [get_shipping_country](WC_Order~get_shipping_country.md) - Get shipping country.
* [get_shipping_first_name](WC_Order~get_shipping_first_name.md) - Get shipping first name.
* [get_shipping_last_name](WC_Order~get_shipping_last_name.md) - Get shipping_last_name.
* [get_shipping_postcode](WC_Order~get_shipping_postcode.md) - Get shipping postcode.
* [get_shipping_state](WC_Order~get_shipping_state.md) - Get shipping state.
* [get_tax_refunded_for_item](WC_Order~get_tax_refunded_for_item.md) - Get the refunded tax amount for a line item.
* [get_total_qty_refunded](WC_Order~get_total_qty_refunded.md) - Get the total number of items refunded.
* [get_total_refunded](WC_Order~get_total_refunded.md) - Get amount already refunded.
* [get_total_refunded_for_item](WC_Order~get_total_refunded_for_item.md) - Get the refunded amount for a line item.
* [get_total_shipping_refunded](WC_Order~get_total_shipping_refunded.md) - Get the total shipping refunded.
* [get_total_tax_refunded](WC_Order~get_total_tax_refunded.md) - Get the total tax refunded.
* [get_total_tax_refunded_by_rate_id](WC_Order~get_total_tax_refunded_by_rate_id.md) - Get total tax refunded by rate ID.
* [get_transaction_id](WC_Order~get_transaction_id.md) - Get transaction d.
* [get_user](WC_Order~get_user.md) - Get the user associated with the order. False for guests.
* [get_user_id](WC_Order~get_user_id.md) - Alias for get_customer_id().
* [get_view_order_url](WC_Order~get_view_order_url.md) - Generates a URL to view an order from the my account page.
* [has_billing_address](WC_Order~has_billing_address.md) - Returns true if the order has a billing address.
* [has_cart_hash](WC_Order~has_cart_hash.md) - See if order matches cart_hash.
* [has_downloadable_item](WC_Order~has_downloadable_item.md) - Returns true if the order contains a downloadable product.
* [has_shipping_address](WC_Order~has_shipping_address.md) - Returns true if the order has a shipping address.
* [is_download_permitted](WC_Order~is_download_permitted.md) - Checks if product download is permitted.
* [is_editable](WC_Order~is_editable.md) - Checks if an order can be edited, specifically for use on the Edit Order screen.
* [is_paid](WC_Order~is_paid.md) - Returns if an order has been paid for based on the order status.
* [key_is_valid](WC_Order~key_is_valid.md) - Check if an order key is valid.
* [maybe_set_date_paid](WC_Order~maybe_set_date_paid.md) - Maybe set date paid.
* [needs_payment](WC_Order~needs_payment.md) - Checks if an order needs payment, based on status and order total.
* [needs_processing](WC_Order~needs_processing.md) - See if the order needs processing before it can be completed.
* [needs_shipping_address](WC_Order~needs_shipping_address.md) - Checks if an order needs display the shipping address, based on shipping method.
* [payment_complete](WC_Order~payment_complete.md) - When a payment is complete this function is called.
* [save](WC_Order~save.md) - Save data to the database.
* [set_billing_address_1](WC_Order~set_billing_address_1.md) - Set billing address line 1.
* [set_billing_address_2](WC_Order~set_billing_address_2.md) - Set billing address line 2.
* [set_billing_city](WC_Order~set_billing_city.md) - Set billing city.
* [set_billing_company](WC_Order~set_billing_company.md) - Set billing company.
* [set_billing_country](WC_Order~set_billing_country.md) - Set billing country.
* [set_billing_email](WC_Order~set_billing_email.md) - Set billing email.
* [set_billing_first_name](WC_Order~set_billing_first_name.md) - Set billing first name.
* [set_billing_last_name](WC_Order~set_billing_last_name.md) - Set billing last name.
* [set_billing_phone](WC_Order~set_billing_phone.md) - Set billing phone.
* [set_billing_postcode](WC_Order~set_billing_postcode.md) - Set billing postcode.
* [set_billing_state](WC_Order~set_billing_state.md) - Set billing state.
* [set_cart_hash](WC_Order~set_cart_hash.md) - Set cart hash.
* [set_created_via](WC_Order~set_created_via.md) - Set created via.
* [set_customer_id](WC_Order~set_customer_id.md) - Set customer id.
* [set_customer_ip_address](WC_Order~set_customer_ip_address.md) - Set customer ip address.
* [set_customer_note](WC_Order~set_customer_note.md) - Set customer note.
* [set_customer_user_agent](WC_Order~set_customer_user_agent.md) - Set customer user agent.
* [set_date_completed](WC_Order~set_date_completed.md) - Set date completed.
* [set_date_paid](WC_Order~set_date_paid.md) - Set date paid.
* [set_order_key](WC_Order~set_order_key.md) - Set order key.
* [set_payment_method](WC_Order~set_payment_method.md) - Set the payment method.
* [set_payment_method_title](WC_Order~set_payment_method_title.md) - Set payment method title.
* [set_shipping_address_1](WC_Order~set_shipping_address_1.md) - Set shipping address line 1.
* [set_shipping_address_2](WC_Order~set_shipping_address_2.md) - Set shipping address line 2.
* [set_shipping_city](WC_Order~set_shipping_city.md) - Set shipping city.
* [set_shipping_company](WC_Order~set_shipping_company.md) - Set shipping company.
* [set_shipping_country](WC_Order~set_shipping_country.md) - Set shipping country.
* [set_shipping_first_name](WC_Order~set_shipping_first_name.md) - Set shipping first name.
* [set_shipping_last_name](WC_Order~set_shipping_last_name.md) - Set shipping last name.
* [set_shipping_postcode](WC_Order~set_shipping_postcode.md) - Set shipping postcode.
* [set_shipping_state](WC_Order~set_shipping_state.md) - Set shipping state.
* [set_status](WC_Order~set_status.md) - Set order status.
* [set_transaction_id](WC_Order~set_transaction_id.md) - Set transaction id.
* [update_status](WC_Order~update_status.md) - Updates status of order immediately.
