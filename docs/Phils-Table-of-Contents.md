## Table of Contents

### global

* Classes
  * [WC_AJAX](WC_AJAX) - WC_Ajax class.
  * [WC_Cart](WC_Cart) - WC_Cart class.
  * [WC_Order](WC_Order) - Order Class.
  * [wpdb](wpdb) - WordPress Database Access Abstraction Object

* Interfaces
  * [WC_Logger_Interface](WC_Logger_Interface) - WC Logger Interface

* Functions
  * [__return_empty_array](__return_empty_array) - Returns an empty array.
  * [__return_empty_string](__return_empty_string) - Returns an empty string.
  * [__return_false](__return_false) - Returns false.
  * [__return_null](__return_null) - Returns null.
  * [__return_true](__return_true) - Returns true.
  * [__return_zero](__return_zero) - Returns 0.
  * [_add_post_type_submenus](_add_post_type_submenus) - Add submenus for post types.
  * [_ajax_wp_die_handler](_ajax_wp_die_handler) - Kill WordPress ajax execution.
  * [_config_wp_home](_config_wp_home) - Retrieve the WordPress home page URL.
  * [_config_wp_siteurl](_config_wp_siteurl) - Retrieve the WordPress site URL.
  * [_count_posts_cache_key](_count_posts_cache_key) - Return the cache key for wp_count_posts() based on the passed arguments.
  * [_default_wp_die_handler](_default_wp_die_handler) - Kills WordPress execution and display HTML message with error message.
  * [_delete_option_fresh_site](_delete_option_fresh_site) - Delete the fresh site option.
  * [_deprecated_argument](_deprecated_argument) - Mark a function argument as deprecated and inform when it has been used.
  * [_deprecated_constructor](_deprecated_constructor) - Marks a constructor as deprecated and informs when it has been used.
  * [_deprecated_file](_deprecated_file) - Mark a file as deprecated and inform when it has been used.
  * [_deprecated_function](_deprecated_function) - Mark a function as deprecated and inform when it has been used.
  * [_deprecated_hook](_deprecated_hook) - Marks a deprecated action or filter hook as deprecated and throws a notice.
  * [_doing_it_wrong](_doing_it_wrong) - Mark something as being incorrectly called.
  * [_filter_query_attachment_filenames](_filter_query_attachment_filenames) - Filters the SQL clauses of an attachment query to include filenames.
  * [_future_post_hook](_future_post_hook) - Hook used to schedule publication for a post marked for the future.
  * [_get_custom_object_labels](_get_custom_object_labels) - Build an object with custom-something object (post type, taxonomy) labels out of a custom-something object
  * [_get_last_post_time](_get_last_post_time) - Gets the timestamp of the last time any post was modified or published.
  * [_http_build_query](_http_build_query) - From php.net (modified by Mark Jaquith to behave like the native PHP5 function).
  * [_json_wp_die_handler](_json_wp_die_handler) - Kill WordPress execution and display JSON message with error message.
  * [_mce_set_direction](_mce_set_direction) - Set the localized direction for MCE plugin.
  * [_page_traverse_name](_page_traverse_name) - Traverse and return all the nested children post names of a root page.
  * [_post_type_meta_capabilities](_post_type_meta_capabilities) - Store or return a list of post type meta caps for map_meta_cap().
  * [_prime_post_caches](_prime_post_caches) - Adds any posts from the given IDs to the cache that do not already exist in cache
  * [_publish_post_hook](_publish_post_hook) - Hook to schedule pings and enclosures when a post is published.
  * [_reset_front_page_settings_for_post](_reset_front_page_settings_for_post) - Reset the page_on_front, show_on_front, and page_for_post settings when a linked page is deleted or trashed.
  * [_scalar_wp_die_handler](_scalar_wp_die_handler) - Kill WordPress execution.
  * [_transition_post_status](_transition_post_status) - Hook for managing future post transitions to published.
  * [_truncate_post_slug](_truncate_post_slug) - Truncate a post slug.
  * [_update_term_count_on_transition_post_status](_update_term_count_on_transition_post_status) - Update the custom taxonomies' term counts when a post's status is changed.
  * [_wp_die_process_input](_wp_die_process_input) - Processes arguments passed to {@see wp_die()} consistently for its handlers.
  * [_wp_json_convert_string](_wp_json_convert_string) - Convert a string to UTF-8, so that it can be safely encoded to JSON.
  * [_wp_json_prepare_data](_wp_json_prepare_data) - Prepares response data to be serialized to JSON.
  * [_wp_json_sanity_check](_wp_json_sanity_check) - Perform sanity checks on data that shall be encoded to JSON.
  * [_wp_mysql_week](_wp_mysql_week) - Return a MySQL expression for selecting the week number based on the start_of_week option.
  * [_wp_privacy_statuses](_wp_privacy_statuses) - Return statuses for privacy requests.
  * [_wp_relative_upload_path](_wp_relative_upload_path) - Return relative path to an uploaded file.
  * [_wp_upload_dir](_wp_upload_dir) - A non-filtered, non-cached version of wp_upload_dir() that doesn't check the path.
  * [_xmlrpc_wp_die_handler](_xmlrpc_wp_die_handler) - Kill WordPress execution and display XML message with error message.
  * [absint](absint) - Convert a value to non-negative integer.
  * [add_magic_quotes](add_magic_quotes) - Walks the array while sanitizing the contents.
  * [add_ping](add_ping) - Add a URL to those already pinged.
  * [add_post_meta](add_post_meta) - Adds a meta field to the given post.
  * [add_post_type_support](add_post_type_support) - Registers support of certain features for a post type.
  * [add_query_arg](add_query_arg) - Retrieves a modified URL query string.
  * [apache_mod_loaded](apache_mod_loaded) - Does the specified module exist in the Apache config?
  * [bool_from_yn](bool_from_yn) - Whether input is yes or no.
  * [build_query](build_query) - Build URL query based on an associative and, or indexed array.
  * [cache_javascript_headers](cache_javascript_headers) - Set the headers for caching for 10 days with JavaScript content type.
  * [check_and_publish_future_post](check_and_publish_future_post) - Publish future post and make sure post ID has future post status.
  * [clean_attachment_cache](clean_attachment_cache) - Will clean the attachment in the cache.
  * [clean_post_cache](clean_post_cache) - Will clean the post in the cache.
  * [create_initial_post_types](create_initial_post_types) - Creates the initial post types when 'init' action is fired.
  * [current_time](current_time) - Retrieve the current time based on specified type.
  * [date_i18n](date_i18n) - Retrieve the date in localized format, based on a sum of Unix timestamp and timezone offset in seconds.
  * [dead_db](dead_db) - Load custom DB error or display WordPress DB error.
  * [delete_post_meta](delete_post_meta) - Deletes a post meta field for the given post ID.
  * [delete_post_meta_by_key](delete_post_meta_by_key) - Deletes everything from post meta matching the given meta key.
  * [delete_post_thumbnail](delete_post_thumbnail) - Removes the thumbnail (featured image) from the given post.
  * [do_enclose](do_enclose) - Check content for video and audio links to add as enclosures.
  * [do_feed](do_feed) - Load the feed template from the use of an action hook.
  * [do_feed_atom](do_feed_atom) - Load either Atom comment feed or Atom posts feed.
  * [do_feed_rdf](do_feed_rdf) - Load the RDF RSS 0.91 Feed template.
  * [do_feed_rss](do_feed_rss) - Load the RSS 1.0 Feed Template.
  * [do_feed_rss2](do_feed_rss2) - Load either the RSS2 comment feed or the RSS2 posts feed.
  * [do_robots](do_robots) - Display the robots.txt file content.
  * [flush_rewrite_rules_on_shop_page_save](flush_rewrite_rules_on_shop_page_save) - Flushes rewrite rules when the shop page (or it's children) gets saved.
  * [get_all_page_ids](get_all_page_ids) - Get a list of page IDs.
  * [get_all_post_type_supports](get_all_post_type_supports) - Get all the post type features
  * [get_allowed_mime_types](get_allowed_mime_types) - Retrieve list of allowed mime types and file extensions.
  * [get_attached_file](get_attached_file) - Retrieve attached file path based on attachment ID.
  * [get_available_post_mime_types](get_available_post_mime_types) - Get all available post MIME types for a given post type.
  * [get_children](get_children) - Retrieve all children of the post parent ID.
  * [get_enclosed](get_enclosed) - Retrieve enclosures already enclosed for a post.
  * [get_extended](get_extended) - Get extended entry info (<!--more-->).
  * [get_file_data](get_file_data) - Retrieve metadata from a file.
  * [get_lastpostdate](get_lastpostdate) - Retrieves the most recent time that a post on the site was published.
  * [get_lastpostmodified](get_lastpostmodified) - Get the most recent time that a post on the site was modified.
  * [get_num_queries](get_num_queries) - Retrieve the number of database queries during the WordPress execution.
  * [get_page](get_page) - Retrieves page data given a page ID or page object.
  * [get_page_by_path](get_page_by_path) - Retrieves a page given its path.
  * [get_page_by_title](get_page_by_title) - Retrieve a page given its title.
  * [get_page_children](get_page_children) - Identify descendants of a given page ID in a list of page objects.
  * [get_page_hierarchy](get_page_hierarchy) - Order the pages with children under parents in a flat list.
  * [get_page_statuses](get_page_statuses) - Retrieve all of the WordPress support page statuses.
  * [get_page_uri](get_page_uri) - Build the URI path for a page.
  * [get_pages](get_pages) - Retrieve an array of pages (or hierarchical post type items).
  * [get_post](get_post) - Retrieves post data given a post ID or post object.
  * [get_post_ancestors](get_post_ancestors) - Retrieves the IDs of the ancestors of a post.
  * [get_post_custom](get_post_custom) - Retrieve post meta fields, based on post ID.
  * [get_post_custom_keys](get_post_custom_keys) - Retrieve meta field names for a post.
  * [get_post_custom_values](get_post_custom_values) - Retrieve values for a custom post field.
  * [get_post_field](get_post_field) - Retrieve data from a post field based on Post ID.
  * [get_post_meta](get_post_meta) - Retrieves a post meta field for the given post ID.
  * [get_post_mime_type](get_post_mime_type) - Retrieve the mime type of an attachment based on the ID.
  * [get_post_mime_types](get_post_mime_types) - Get default post mime types.
  * [get_post_stati](get_post_stati) - Get a list of post statuses.
  * [get_post_status](get_post_status) - Retrieve the post status based on the post ID.
  * [get_post_status_object](get_post_status_object) - Retrieve a post status object by name.
  * [get_post_statuses](get_post_statuses) - Retrieve all of the WordPress supported post statuses.
  * [get_post_type](get_post_type) - Retrieves the post type of the current post or of a given post.
  * [get_post_type_capabilities](get_post_type_capabilities) - Build an object with all post type capabilities out of a post type object
  * [get_post_type_labels](get_post_type_labels) - Builds an object with all post type labels out of a post type object.
  * [get_post_type_object](get_post_type_object) - Retrieves a post type object by name.
  * [get_post_types](get_post_types) - Get a list of all registered post type objects.
  * [get_post_types_by_support](get_post_types_by_support) - Retrieves a list of post type names that support a specific feature.
  * [get_posts](get_posts) - Retrieves an array of the latest posts, or posts matching the given criteria.
  * [get_posts_by_author_sql](get_posts_by_author_sql) - Retrieve the post SQL based on capability, author, and type.
  * [get_private_posts_cap_sql](get_private_posts_cap_sql) - Retrieve the private post SQL based on capability.
  * [get_pung](get_pung) - Retrieve URLs already pinged for a post.
  * [get_status_header_desc](get_status_header_desc) - Retrieve the description for the HTTP status.
  * [get_temp_dir](get_temp_dir) - Determine a writable directory for temporary files.
  * [get_to_ping](get_to_ping) - Retrieve URLs that need to be pinged.
  * [get_weekstartend](get_weekstartend) - Get the week start and end from the datetime or date string from MySQL.
  * [get_woocommerce_api_url](get_woocommerce_api_url) - Get the URL to the WooCommerce REST API.
  * [get_woocommerce_currencies](get_woocommerce_currencies) - Get full list of currency codes.
  * [get_woocommerce_currency](get_woocommerce_currency) - Get Base Currency Code.
  * [get_woocommerce_currency_symbol](get_woocommerce_currency_symbol) - Get Currency symbol.
  * [human_readable_duration](human_readable_duration) - Convert a duration to human readable format.
  * [is_blog_installed](is_blog_installed) - Determines whether WordPress is already installed.
  * [is_lighttpd_before_150](is_lighttpd_before_150) - Is the server running earlier than 1.5.0 version of lighttpd?
  * [is_local_attachment](is_local_attachment) - Determines whether an attachment URI is local and really an attachment.
  * [is_new_day](is_new_day) - Determines whether the publish date of the current post in the loop is different from the publish date of the previous post in the loop.
  * [is_post_type_hierarchical](is_post_type_hierarchical) - Whether the post type is hierarchical.
  * [is_post_type_viewable](is_post_type_viewable) - Determines whether a post type is considered "viewable".
  * [is_serialized](is_serialized) - Check value to find if it was serialized.
  * [is_serialized_string](is_serialized_string) - Check whether serialized data is of string type.
  * [is_sticky](is_sticky) - Determines whether a post is sticky.
  * [maybe_serialize](maybe_serialize) - Serialize data, if needed.
  * [maybe_unserialize](maybe_unserialize) - Unserialize value only if it was serialized.
  * [mysql2date](mysql2date) - Convert given date string into a different format.
  * [nocache_headers](nocache_headers) - Set the headers to prevent caching for the different browsers.
  * [number_format_i18n](number_format_i18n) - Convert float number to format based on the locale.
  * [path_is_absolute](path_is_absolute) - Test if a given filesystem path is absolute.
  * [path_join](path_join) - Join two filesystem paths together.
  * [post_type_exists](post_type_exists) - Determines whether a post type is registered.
  * [post_type_supports](post_type_supports) - Check a post type's support for a given feature.
  * [register_post_meta](register_post_meta) - Registers a meta key for posts.
  * [register_post_status](register_post_status) - Register a post status. Do not use before init.
  * [register_post_type](register_post_type) - Registers a post type.
  * [remove_post_type_support](remove_post_type_support) - Remove support for a feature from a post type.
  * [remove_query_arg](remove_query_arg) - Removes an item or items from a query string.
  * [sanitize_post](sanitize_post) - Sanitizes every post field.
  * [sanitize_post_field](sanitize_post_field) - Sanitizes a post field based on context.
  * [send_nosniff_header](send_nosniff_header) - Send a HTTP header to disable content type sniffing in browsers which support it.
  * [set_post_thumbnail](set_post_thumbnail) - Sets the post thumbnail (featured image) for the given post.
  * [set_post_type](set_post_type) - Update the post type for the post ID.
  * [size_format](size_format) - Convert number of bytes largest unit bytes will fit into.
  * [smilies_init](smilies_init) - Convert smiley code to the icon graphic file equivalent.
  * [status_header](status_header) - Set HTTP status header.
  * [stick_post](stick_post) - Make a post sticky.
  * [trackback_url_list](trackback_url_list) - Do trackbacks for a list of URLs.
  * [unregister_post_meta](unregister_post_meta) - Unregisters a meta key for posts.
  * [unregister_post_type](unregister_post_type) - Unregisters a post type.
  * [unstick_post](unstick_post) - Un-stick a post.
  * [update_attached_file](update_attached_file) - Update attachment file path based on attachment ID.
  * [update_post_cache](update_post_cache) - Updates posts in cache.
  * [update_post_caches](update_post_caches) - Call major cache updating functions for list of Post objects.
  * [update_post_meta](update_post_meta) - Updates a post meta field based on the given post ID.
  * [update_postmeta_cache](update_postmeta_cache) - Updates metadata cache for list of post IDs.
  * [wc_add_number_precision](wc_add_number_precision) - Add precision to a number and return a number.
  * [wc_add_number_precision_deep](wc_add_number_precision_deep) - Add precision to an array of number and return an array of int.
  * [wc_api_hash](wc_api_hash) - WC API - Hash.
  * [wc_array_cartesian](wc_array_cartesian) - Find all possible combinations of values from the input array and return in a logical order.
  * [wc_back_link](wc_back_link) - Outputs a "back" link so admin screens can easily jump back a page.
  * [wc_body_class](wc_body_class) - Add body classes for WC pages.
  * [wc_checkout_fields_uasort_comparison](wc_checkout_fields_uasort_comparison) - User to sort checkout fields based on priority with uasort.
  * [wc_checkout_privacy_policy_text](wc_checkout_privacy_policy_text) - Render privacy policy text on the checkout.
  * [wc_cleanup_logs](wc_cleanup_logs) - Trigger logging cleanup using the logging class.
  * [wc_cleanup_session_data](wc_cleanup_session_data) - Cleans up session data - cron callback.
  * [wc_create_order](wc_create_order) - Create a new order programmatically.
  * [wc_decimal_to_fraction](wc_decimal_to_fraction) - Convert a decimal (e.g. 3.5) to a fraction (e.g. 7/2). From: https://www.designedbyaturtle.co.uk/2015/converting-a-decimal-to-a-fraction-in-php
  * [wc_delete_expired_transients](wc_delete_expired_transients) - Delete expired transients.
  * [wc_display_product_attributes](wc_display_product_attributes) - Outputs a list of product attributes for a product.
  * [wc_empty_cart_message](wc_empty_cart_message) - Show notice if cart is empty.
  * [wc_enable_wc_plugin_headers](wc_enable_wc_plugin_headers) - Read in WooCommerce headers when reading plugin headers.
  * [wc_enqueue_js](wc_enqueue_js) - Queue some JavaScript code to be output in the footer.
  * [wc_fix_product_attachment_link](wc_fix_product_attachment_link) - Prevent product attachment links from breaking when using complex rewrite structures.
  * [wc_fix_rewrite_rules](wc_fix_rewrite_rules) - Various rewrite rule fixes.
  * [wc_format_country_state_string](wc_format_country_state_string) - Formats a string in the format COUNTRY:STATE into an array.
  * [wc_gallery_noscript](wc_gallery_noscript) - Show the gallery if JS is disabled.
  * [wc_generator_tag](wc_generator_tag) - Output generator tag to aid debugging.
  * [wc_get_base_location](wc_get_base_location) - Get the store's base location.
  * [wc_get_cart_remove_url](wc_get_cart_remove_url) - Gets the url to remove an item from the cart.
  * [wc_get_cart_undo_url](wc_get_cart_undo_url) - Gets the url to re-add an item into the cart.
  * [wc_get_cart_url](wc_get_cart_url) - Gets the url to the cart page.
  * [wc_get_checkout_url](wc_get_checkout_url) - Gets the url to the checkout page.
  * [wc_get_credit_card_type_label](wc_get_credit_card_type_label) - Get a nice name for credit card providers.
  * [wc_get_customer_default_location](wc_get_customer_default_location) - Get the customer's default location.
  * [wc_get_default_product_rows_per_page](wc_get_default_product_rows_per_page) - Get the default rows setting - this is how many product rows will be shown in loops.
  * [wc_get_default_products_per_row](wc_get_default_products_per_row) - Get the default columns setting - this is how many products will be shown per row in loops.
  * [wc_get_formatted_cart_item_data](wc_get_formatted_cart_item_data) - Gets and formats a list of cart item data + variations for display on the frontend.
  * [wc_get_gallery_image_html](wc_get_gallery_image_html) - Get HTML for a gallery image.
  * [wc_get_image_size](wc_get_image_size) - Get an image size by name or defined dimensions.
  * [wc_get_log_file_name](wc_get_log_file_name) - Get a log file name.
  * [wc_get_log_file_path](wc_get_log_file_path) - Get a log file path.
  * [wc_get_logger](wc_get_logger) - Get a shared logger instance.
  * [wc_get_loop_class](wc_get_loop_class) - Get classname for woocommerce loops.
  * [wc_get_loop_prop](wc_get_loop_prop) - Gets a property from the woocommerce_loop global.
  * [wc_get_page_children](wc_get_page_children) - Recursively get page children.
  * [wc_get_permalink_structure](wc_get_permalink_structure) - Get permalink settings for things like products and taxonomies.
  * [wc_get_post_data_by_key](wc_get_post_data_by_key) - Get an item of post data if set, otherwise return a default value.
  * [wc_get_price_html_from_text](wc_get_price_html_from_text) - Returns a 'from' prefix if you want to show where prices start at.
  * [wc_get_privacy_policy_text](wc_get_privacy_policy_text) - Get the privacy policy text, if set.
  * [wc_get_product_cat_class](wc_get_product_cat_class) - Get the classes for the product cat div.
  * [wc_get_product_class](wc_get_product_class) - Retrieves the classes for the post div as an array.
  * [wc_get_product_taxonomy_class](wc_get_product_taxonomy_class) - Get product taxonomy HTML classes.
  * [wc_get_rating_html](wc_get_rating_html) - Get HTML for ratings.
  * [wc_get_relative_url](wc_get_relative_url) - Make a URL relative, if possible.
  * [wc_get_rounding_precision](wc_get_rounding_precision) - Get rounding precision for internal WC calculations. Will increase the precision of wc_get_price_decimals by 2 decimals, unless WC_ROUNDING_PRECISION is set to a higher number.
  * [wc_get_server_database_version](wc_get_server_database_version) - Retrieves the MySQL server version. Based on $wpdb.
  * [wc_get_shipping_method_count](wc_get_shipping_method_count) - Gets number of shipping methods currently enabled. Used to identify if shipping is configured.
  * [wc_get_star_rating_html](wc_get_star_rating_html) - Get HTML for star rating.
  * [wc_get_stock_html](wc_get_stock_html) - Get HTML to show product stock.
  * [wc_get_tax_rounding_mode](wc_get_tax_rounding_mode) - Get rounding mode for internal tax calculations.
  * [wc_get_template](wc_get_template) - Get other templates (e.g. product attributes) passing attributes and including the file.
  * [wc_get_template_html](wc_get_template_html) - Like wc_get_template, but returns the HTML instead of outputting.
  * [wc_get_template_part](wc_get_template_part) - Get template part (for templates like the shop-loop).
  * [wc_get_terms_and_conditions_checkbox_text](wc_get_terms_and_conditions_checkbox_text) - Get the terms and conditons checkbox text, if set.
  * [wc_get_theme_slug_for_templates](wc_get_theme_slug_for_templates) - Get a slug identifying the current theme.
  * [wc_get_theme_support](wc_get_theme_support) - Return "theme support" values from the current theme, if set.
  * [wc_get_user_agent](wc_get_user_agent) - Get user agent string.
  * [wc_get_var](wc_get_var) - Get data if set, otherwise return a default value or null. Prevents notices when data is not set.
  * [wc_get_wildcard_postcodes](wc_get_wildcard_postcodes) - Return a list of potential postcodes for wildcard searching.
  * [wc_help_tip](wc_help_tip) - Display a WooCommerce help tip.
  * [wc_is_active_theme](wc_is_active_theme) - See if theme/s is activate or not.
  * [wc_is_external_resource](wc_is_external_resource) - See if a resource is remote.
  * [wc_list_pluck](wc_list_pluck) - Based on wp_list_pluck, this calls a method instead of returning a property.
  * [wc_locate_template](wc_locate_template) - Locate a template and return the path for inclusion.
  * [wc_logout_url](wc_logout_url) - Get logout endpoint.
  * [wc_mail](wc_mail) - Send HTML emails from WooCommerce.
  * [wc_make_phone_clickable](wc_make_phone_clickable) - Convert plaintext phone number to clickable phone number.
  * [wc_maybe_define_constant](wc_maybe_define_constant) - Define a constant if it is not already defined.
  * [wc_ms_protect_download_rewite_rules](wc_ms_protect_download_rewite_rules) - Protect downloads from ms-files.php in multisite.
  * [wc_no_js](wc_no_js) - NO JS handling.
  * [wc_nocache_headers](wc_nocache_headers) - Wrapper for nocache_headers which also disables page caching.
  * [wc_page_noindex](wc_page_noindex) - Disable search engines indexing core, dynamic, cart/checkout pages.
  * [wc_postcode_location_matcher](wc_postcode_location_matcher) - Used by shipping zones and taxes to compare a given $postcode to stored postcodes to find matches for numerical ranges, and wildcards.
  * [wc_prevent_adjacent_posts_rel_link_wp_head](wc_prevent_adjacent_posts_rel_link_wp_head) - Remove adjacent_posts_rel_link_wp_head - pointless for products.
  * [wc_prevent_dangerous_auto_updates](wc_prevent_dangerous_auto_updates) - Prevent auto-updating the WooCommerce plugin on major releases if there are untested extensions active.
  * [wc_prevent_endpoint_indexing](wc_prevent_endpoint_indexing) - No index our endpoints. Prevent indexing pages like order-received.
  * [wc_print_js](wc_print_js) - Output any queued javascript code in the footer.
  * [wc_print_r](wc_print_r) - Prints human-readable information about a variable.
  * [wc_privacy_policy_page_id](wc_privacy_policy_page_id) - Get the privacy policy page ID.
  * [wc_privacy_policy_text](wc_privacy_policy_text) - Output privacy policy text. This is custom text which can be added via the customizer/privacy settings section.
  * [wc_product_attribute_uasort_comparison](wc_product_attribute_uasort_comparison) - Used to sort products attributes with uasort.
  * [wc_product_cat_class](wc_product_cat_class) - Display the classes for the product cat div.
  * [wc_product_class](wc_product_class) - Display the classes for the product div.
  * [wc_product_post_class](wc_product_post_class) - Adds extra post classes for products.
  * [wc_products_rss_feed](wc_products_rss_feed) - Products RSS Feed.
  * [wc_query_string_form_fields](wc_query_string_form_fields) - Outputs hidden form inputs for each query string variable.
  * [wc_rand_hash](wc_rand_hash) - Generate a rand hash.
  * [wc_register_default_log_handler](wc_register_default_log_handler) - Registers the default log handler.
  * [wc_registration_privacy_policy_text](wc_registration_privacy_policy_text) - Render privacy policy text on the register forms.
  * [wc_remove_number_precision](wc_remove_number_precision) - Remove precision from a number and return a float.
  * [wc_remove_number_precision_deep](wc_remove_number_precision_deep) - Remove precision from an array of number and return an array of int.
  * [wc_replace_policy_page_link_placeholders](wc_replace_policy_page_link_placeholders) - Replaces placeholders with links to WooCommerce policy pages.
  * [wc_reset_loop](wc_reset_loop) - Resets the woocommerce_loop global.
  * [wc_reset_product_grid_settings](wc_reset_product_grid_settings) - Reset the product grid settings when a new theme is activated.
  * [wc_restore_locale](wc_restore_locale) - Switch WooCommerce language to original.
  * [wc_round_discount](wc_round_discount) - Round discount.
  * [wc_selected](wc_selected) - Return the html selected attribute if stringified $value is found in array of stringified $options or if stringified $value is the same as scalar stringified $options.
  * [wc_send_frame_options_header](wc_send_frame_options_header) - When loading sensitive checkout or account pages, send a HTTP header to limit rendering of pages to same origin iframes for security reasons.
  * [wc_set_loop_prop](wc_set_loop_prop) - Sets a property in the woocommerce_loop global.
  * [wc_set_time_limit](wc_set_time_limit) - Wrapper for set_time_limit to see if it is enabled.
  * [wc_setcookie](wc_setcookie) - Set a cookie - wrapper for setcookie using WP constants.
  * [wc_setup_loop](wc_setup_loop) - Sets up the woocommerce_loop global from the passed args or from the main query.
  * [wc_setup_product_data](wc_setup_product_data) - When the_post is called, put product data into a global.
  * [wc_shipping_zone_method_order_uasort_comparison](wc_shipping_zone_method_order_uasort_comparison) - Used to sort shipping zone methods with uasort.
  * [wc_switch_to_site_locale](wc_switch_to_site_locale) - Switch WooCommerce to site language.
  * [wc_template_redirect](wc_template_redirect) - Handle redirects before content is output - hooked into template_redirect so is_page works.
  * [wc_terms_and_conditions_checkbox_enabled](wc_terms_and_conditions_checkbox_enabled) - See if the checkbox is enabled or not based on the existance of the terms page and checkbox text.
  * [wc_terms_and_conditions_checkbox_text](wc_terms_and_conditions_checkbox_text) - Output t&c checkbox text.
  * [wc_terms_and_conditions_page_content](wc_terms_and_conditions_page_content) - Output t&c page's content (if set). The page can be set from checkout settings.
  * [wc_terms_and_conditions_page_id](wc_terms_and_conditions_page_id) - Get the terms and conditons page ID.
  * [wc_transaction_query](wc_transaction_query) - Run a MySQL transaction query, if supported.
  * [wc_uasort_comparison](wc_uasort_comparison) - User to sort two values with ausort.
  * [wc_update_order](wc_update_order) - Update an order. Uses wc_create_order.
  * [win_is_writable](win_is_writable) - Workaround for Windows bug in is_writable() function
  * [woocommerce_output_all_notices](woocommerce_output_all_notices) - Outputs all queued notices on WC pages.
  * [woocommerce_product_loop](woocommerce_product_loop) - Should the WooCommerce loop be displayed?
  * [woocommerce_register_shipping_method](woocommerce_register_shipping_method) - Register a shipping method.
  * [wp](wp) - Set up the WordPress query.
  * [wp_add_post_tags](wp_add_post_tags) - Add tags to a post.
  * [wp_add_trashed_suffix_to_post_name_for_post](wp_add_trashed_suffix_to_post_name_for_post) - Adds a trashed suffix for a given post.
  * [wp_add_trashed_suffix_to_post_name_for_trashed_posts](wp_add_trashed_suffix_to_post_name_for_trashed_posts) - Adds a suffix if any trashed posts have a given slug.
  * [wp_after_insert_post](wp_after_insert_post) - Fires actions after a post, its terms and meta data has been saved.
  * [wp_array_slice_assoc](wp_array_slice_assoc) - Extract a slice of an array, given a list of keys.
  * [wp_attachment_is](wp_attachment_is) - Verifies an attachment is of a given type.
  * [wp_attachment_is_image](wp_attachment_is_image) - Determines whether an attachment is an image.
  * [wp_cache_set_posts_last_changed](wp_cache_set_posts_last_changed) - Sets the last changed time for the 'posts' cache group.
  * [wp_check_filetype](wp_check_filetype) - Retrieve the file type from the file name.
  * [wp_check_filetype_and_ext](wp_check_filetype_and_ext) - Attempt to determine the real file type of a file.
  * [wp_check_for_changed_dates](wp_check_for_changed_dates) - Check for changed dates for published post objects and save the old date.
  * [wp_check_for_changed_slugs](wp_check_for_changed_slugs) - Check for changed slugs for published post objects and save the old slug.
  * [wp_check_jsonp_callback](wp_check_jsonp_callback) - Checks that a JSONP callback is a valid JavaScript callback.
  * [wp_check_post_hierarchy_for_loops](wp_check_post_hierarchy_for_loops) - Check the given subset of the post hierarchy for hierarchy loops.
  * [wp_count_attachments](wp_count_attachments) - Count number of attachments for the mime type(s).
  * [wp_count_posts](wp_count_posts) - Count number of posts of a post type and if user has permissions to view.
  * [wp_delete_attachment](wp_delete_attachment) - Trash or delete an attachment.
  * [wp_delete_attachment_files](wp_delete_attachment_files) - Deletes all files that belong to the given attachment.
  * [wp_delete_auto_drafts](wp_delete_auto_drafts) - Delete auto-drafts for new posts that are > 7 days old.
  * [wp_delete_post](wp_delete_post) - Trash or delete a post or page.
  * [wp_die](wp_die) - Kill WordPress execution and display HTML message with error message.
  * [wp_ext2type](wp_ext2type) - Retrieve the file type based on the extension name.
  * [wp_extract_urls](wp_extract_urls) - Use RegEx to extract URLs from arbitrary content.
  * [wp_filter_object_list](wp_filter_object_list) - Filters a list of objects, based on a set of key => value arguments.
  * [wp_get_attachment_caption](wp_get_attachment_caption) - Retrieves the caption for an attachment.
  * [wp_get_attachment_metadata](wp_get_attachment_metadata) - Retrieves attachment metadata for attachment ID.
  * [wp_get_attachment_thumb_file](wp_get_attachment_thumb_file) - Retrieve thumbnail for an attachment.
  * [wp_get_attachment_thumb_url](wp_get_attachment_thumb_url) - Retrieve URL for an attachment thumbnail.
  * [wp_get_attachment_url](wp_get_attachment_url) - Retrieve the URL for an attachment.
  * [wp_get_ext_types](wp_get_ext_types) - Retrieves the list of common file extensions and their types.
  * [wp_get_http_headers](wp_get_http_headers) - Retrieve HTTP Headers from URL.
  * [wp_get_image_mime](wp_get_image_mime) - Returns the real mime type of an image file.
  * [wp_get_mime_types](wp_get_mime_types) - Retrieve list of mime types and file extensions.
  * [wp_get_nocache_headers](wp_get_nocache_headers) - Get the header information to prevent caching.
  * [wp_get_original_image_path](wp_get_original_image_path) - Retrieves the path to an uploaded image file.
  * [wp_get_original_image_url](wp_get_original_image_url) - Retrieve the URL to an original attachment image.
  * [wp_get_original_referer](wp_get_original_referer) - Retrieve original referer that was posted, if it exists.
  * [wp_get_post_categories](wp_get_post_categories) - Retrieve the list of categories for a post.
  * [wp_get_post_parent_id](wp_get_post_parent_id) - Returns the ID of the post's parent.
  * [wp_get_post_tags](wp_get_post_tags) - Retrieve the tags for a post.
  * [wp_get_post_terms](wp_get_post_terms) - Retrieves the terms for a post.
  * [wp_get_raw_referer](wp_get_raw_referer) - Retrieves unvalidated referer from '_wp_http_referer' or HTTP referer.
  * [wp_get_recent_posts](wp_get_recent_posts) - Retrieve a number of recent posts.
  * [wp_get_referer](wp_get_referer) - Retrieve referer from '_wp_http_referer' or HTTP referer.
  * [wp_get_upload_dir](wp_get_upload_dir) - Retrieves uploads directory information.
  * [wp_insert_attachment](wp_insert_attachment) - Insert an attachment.
  * [wp_insert_post](wp_insert_post) - Insert or update a post.
  * [wp_is_numeric_array](wp_is_numeric_array) - Determines if the variable is a numeric-indexed array.
  * [wp_is_writable](wp_is_writable) - Determine if a directory is writable.
  * [wp_json_encode](wp_json_encode) - Encode a variable into JSON, with some sanity checks.
  * [wp_list_filter](wp_list_filter) - Filters a list of objects, based on a set of key => value arguments.
  * [wp_list_pluck](wp_list_pluck) - Pluck a certain field out of each object in a list.
  * [wp_list_sort](wp_list_sort) - Sorts a list of objects, based on one or more orderby arguments.
  * [wp_match_mime_types](wp_match_mime_types) - Check a MIME-Type against a list.
  * [wp_maybe_decline_date](wp_maybe_decline_date) - Determines if the date should be declined.
  * [wp_maybe_load_widgets](wp_maybe_load_widgets) - Determines if Widgets library should be loaded.
  * [wp_mime_type_icon](wp_mime_type_icon) - Retrieve the icon for a MIME type or attachment.
  * [wp_mkdir_p](wp_mkdir_p) - Recursive directory creation based on full path.
  * [wp_nonce_ays](wp_nonce_ays) - Display "Are You Sure" message to confirm the action being taken.
  * [wp_nonce_field](wp_nonce_field) - Retrieve or display nonce hidden field for forms.
  * [wp_nonce_url](wp_nonce_url) - Retrieve URL with nonce added to URL query.
  * [wp_normalize_path](wp_normalize_path) - Normalize a filesystem path.
  * [wp_ob_end_flush_all](wp_ob_end_flush_all) - Flush all output buffers for PHP 5.2.
  * [wp_original_referer_field](wp_original_referer_field) - Retrieve or display original referer hidden field for forms.
  * [wp_parse_args](wp_parse_args) - Merge user defined arguments into defaults array.
  * [wp_parse_id_list](wp_parse_id_list) - Clean up an array, comma- or space-separated list of IDs.
  * [wp_parse_list](wp_parse_list) - Cleans up an array, comma- or space-separated list of scalar values.
  * [wp_parse_slug_list](wp_parse_slug_list) - Clean up an array, comma- or space-separated list of slugs.
  * [wp_post_mime_type_where](wp_post_mime_type_where) - Convert MIME types into SQL.
  * [wp_publish_post](wp_publish_post) - Publish a post by transitioning the post status.
  * [wp_queue_posts_for_term_meta_lazyload](wp_queue_posts_for_term_meta_lazyload) - Queues posts for lazy-loading of term meta.
  * [wp_referer_field](wp_referer_field) - Retrieve or display referer hidden field for forms.
  * [wp_remote_fopen](wp_remote_fopen) - HTTP request for URI to retrieve content.
  * [wp_removable_query_args](wp_removable_query_args) - Returns an array of single-use query variable names that can be removed from a URL.
  * [wp_send_json](wp_send_json) - Send a JSON response back to an Ajax request.
  * [wp_send_json_error](wp_send_json_error) - Send a JSON response back to an Ajax request, indicating failure.
  * [wp_send_json_success](wp_send_json_success) - Send a JSON response back to an Ajax request, indicating success.
  * [wp_set_post_categories](wp_set_post_categories) - Set categories for a post.
  * [wp_set_post_tags](wp_set_post_tags) - Set the tags for a post.
  * [wp_set_post_terms](wp_set_post_terms) - Set the terms for a post.
  * [wp_transition_post_status](wp_transition_post_status) - Fires actions related to the transitioning of a post's status.
  * [wp_trash_post](wp_trash_post) - Move a post or page to the Trash
  * [wp_trash_post_comments](wp_trash_post_comments) - Moves comments for a post to the Trash.
  * [wp_unique_filename](wp_unique_filename) - Get a filename that is sanitized and unique for the given directory.
  * [wp_unique_post_slug](wp_unique_post_slug) - Computes a unique slug for the post, when given the desired slug and some post details.
  * [wp_untrash_post](wp_untrash_post) - Restores a post from the Trash.
  * [wp_untrash_post_comments](wp_untrash_post_comments) - Restore comments for a post from the Trash.
  * [wp_untrash_post_set_previous_status](wp_untrash_post_set_previous_status) - Filter callback which sets the status of an untrashed post to its previous status.
  * [wp_update_attachment_metadata](wp_update_attachment_metadata) - Updates metadata for an attachment.
  * [wp_update_post](wp_update_post) - Update a post with new post data.
  * [wp_upload_bits](wp_upload_bits) - Create a file in the upload folder with given content.
  * [wp_upload_dir](wp_upload_dir) - Get an array containing the current upload directory's path and url.
  * [wp_widgets_add_menu](wp_widgets_add_menu) - Append the Widgets menu to the themes main menu.
  * [xmlrpc_getpostcategory](xmlrpc_getpostcategory) - Retrieve the post category or categories from XMLRPC XML.
  * [xmlrpc_getposttitle](xmlrpc_getposttitle) - Retrieve post title from XMLRPC XML.
  * [xmlrpc_removepostdata](xmlrpc_removepostdata) - XMLRPC XML content without title and category elements.

### RequestClient\Request

* Classes
  * [Cookie](RequestClient_Request_Cookie) - Class Cookie

### RequestClient\Request2

* Classes
  * [Cookie](RequestClient_Request2_Cookie) - Class Cookie

* Traits
  * [ezcReflectionReturnInfo](RequestClient_Request2_ezcReflectionReturnInfo)

* Functions
  * [filterGetValue2](RequestClient_Request2_filterGetValue2)