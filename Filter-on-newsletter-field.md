## Overview

The purpose of this option is to allow developers to create a function that controls the HTML for the checkbox found on the checkout page. The function is purely cosmetic. Developers may create an override PHP file placed in their theme's directory. This allows them to edit or add HTML and change the 'priority' for when the function gets loaded; along with the proper WooCommerce event to render in the location on the page of their choice. 

There are 2 general steps necessary for this feature to be enabled:

1. Creating a custom overriding function that contains code that will be used for data morphing. 
2. Add a filter with the newly created function with the same name in it. This allows the plugin to call the filter and run through the override.


***


## Checkout Page Hook

```
function mailchimp_filter_for_checkout_field ($checkbox_html, $status, $label) {
    $new_label = "Would you like to subscribe to our newsletter, please and thank you?";
    return str_ireplace( $label, $new_label, $checkbox_html );
}

add_filter('mailchimp_woocommerce_newsletter_field', 'mailchimp_filter_for_checkout_field', 10, 3);
```

## My Account Page Hook

When a customer has an account, visiting their profile, you can render a new label, or you can even alter the returned HTML to display. Please note this will only show when a customer is NOT currently subscribed, giving them an opportunity to subscribe to your list. In order to unsubscribe, the customer must explicitly click an `unsubscribe` link from a campaign coming from Mailchimp.

```
function mailchimp_filter_for_my_account_field ($checkbox_html, $status, $label) {
    $new_label = "Would you like to subscribe to our newsletter, please and thank you?";
    return str_ireplace( $label, $new_label, $checkbox_html );
}

add_filter('mailchimp_woocommerce_my_account_field', 'mailchimp_filter_for_my_account_field', 10, 3);
```

## Admin Overrides

As a store owner, you have the ability to `subscribe` or mark your customers as `transactional` directly from the `profile` page in your Wordpress admin. This is convenient for store owners that might be troubleshooting subscriber status on a particular customer, or group of cutsomers.