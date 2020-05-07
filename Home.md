[Mailchimp for WooCommerce](https://wordpress.org/plugins/mailchimp-for-woocommerce/) is a plugin for Wordpress, and that syncs e-commerce data between Mailchimp and WooCommerce. 

This wiki is designed to address advanced workflows and features available for developers, and also provide a path to resolving the most common issues we see in the forums.

Before getting started, verify you are using the most up to date [plugin version](https://wordpress.org/plugins/mailchimp-for-woocommerce/).

#### Issues
##### My Store Isn't Syncing
* Your server might not have `WP CRON` enabled. Please enable it or use the CLI version. [troubleshoot](https://github.com/mailchimp/mc-woocommerce/wiki/Advanced-Queue-Setup-In-CLI-mode)
* Your server is using a cache like REDIS or MEMCACHED. [troubleshoot](https://github.com/mailchimp/mc-woocommerce/wiki/Using-Caches)
* Your server might need to specify your IP to get around shared hosting environment issues. [troubleshoot](https://github.com/mailchimp/mc-woocommerce/wiki/Configuration-for-outbound-IP-address)
* Your server might be getting blocked by the API gateway Akamai. [troubleshoot](https://github.com/mailchimp/mc-woocommerce/wiki/Troubleshooting-CURL-Errors)

##### The sync is taking a long time to complete
* If you're a lower traffic store, it might be related to the WP CRON not being triggered by normal traffic. [how to configure](https://github.com/mailchimp/mc-woocommerce/wiki/WP-CRON-scheduler)
* You may also use the CLI version. This is the recommended approach for any larger store. [how to configure](https://github.com/mailchimp/mc-woocommerce/wiki/Advanced-Queue-Setup-In-CLI-mode).
* Also for high volume stores, please consider using the Action Scheduler's [high volume configuration](https://actionscheduler.org/perf/).