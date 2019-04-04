**This feature will be active in version 2.1.15+**

## Why we created this feature? 

Advanced users needed a way to customize various plugin functions by using the typical “remove_action” + “add_action” to replace our events with custom functions of their own. Some use cases would be to have full control over rendering the newsletter checkbox - or enabling / disabling Abandoned Cart tracking etc. Anyone needing to override certain areas of the plugin will have more control and options than before.

## What was our solution?
We provided a way for users to remove our action by exposing the following classes as globals:  

`MailChimp_WooCommerce_Admin::instance();`

`MailChimp_Newsletter::instance();`

`MailChimp_Service::instance();`

Using the **‘singleton pattern’** one can reference the correct object instance while removing actions without having to change the plugin core files, impacting on it's future updates.
How to implement? 

Please reference the official wordpress documentation for removing filters here.

Example:
```
$service = MailChimp_Newsletter::instance();
remove_action('woocommerce_register_form', array($service, 'applyNewsletterField'), 10);
```