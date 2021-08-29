We've had a few requests to disable cookies for site shoppers. We've decided that the best way for our plugin to handle this is by allowing a custom function ( true or false ) for whether or not the cookie should be allowed. 

Typically people just request "no" or "yes" to using any cookies, so the easiest way to turn these off would be to return false in this custom filter. We will pass in the cookie name as the only argument if you need to further customize the experience. 

Keep in mind that you will lose abandoned cart automations for all guest customers if you return false on this filter, but logged in users will pass over as expected. The custom callback is only for cookies used by Mailchimp, which are very limited like:

```
// cookies used
// mailchimp_user_email
// mailchimp_landing_site
// mailchimp_campaign_id
// mailchimp_user_previous_email
// the cookie name will be whatever we're trying to set. return true if allowed, false if not allowed.
function custom_cookie_callback_function($cookie_name) {
    return false;
}

add_filter( 'mailchimp_allowed_to_use_cookie', 'custom_cookie_callback_function', 10, 1 );
```

## Cookies are stored for 30 days.


### mailchimp_user_email

This is the shopper’s email address. We use this to track cart data and also allow for Mailchimp to send the shopper back to your site to reload the cart from any device and make sure the cart is populated correctly.

### mailchimp_landing_site

This is the “first page” the customer lands on.

### mailchimp.cart.previous_email

This is for the use case that the customer “had” an email saved in the session, but then changed it. We use this for deleting old cart data, and starting fresh.

### mailchimp.cart.current_email

This is the shoppers current email in session, to be compared against the “previous email” – but is directly related to the mailchimp_user_email.