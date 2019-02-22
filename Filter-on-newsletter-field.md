The purpose of this option is to allow developers to create a function that controls the HTML for the checkbox found on the checkout page. The function is purely cosmetic.

`We provide a developer filter hook called "mailchimp_woocommerce_newsletter_field" which will provide the arguments of ($checkbox_html, $status, $label)`

Developers may create an override PHP file placed in their theme's directory. This allows them to edit or add HTML and change the 'priority' for when the function gets loaded; along with the proper WooCommerce event to render in the location on the page of their choice.


There are 2 general steps necessary for this feature to be enabled:
1. Creating a custom overriding function that contains code that will be used for data morphing. 
2. Add a filter with the newly created function with the same name in it. This allows the plugin to call the filter and run through the override.