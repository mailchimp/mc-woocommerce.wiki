## How to submit a user as subscribed

If you're using a 3rd party plugin for capturing user data, consider adding these lines of code in your submission process. This will tell the Mailchimp plugin to sync the user data as "subscribed". 

```
// assuming you already have the user created
update_user_meta( $user->ID, 'mailchimp_woocommerce_is_subscribed', '1' );

// fire the update event
mailchimp_handle_or_queue( new MailChimp_WooCommerce_User_Submit( $user->ID, true ) );
```
