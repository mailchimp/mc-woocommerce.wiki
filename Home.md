[Mailchimp for WooCommerce](https://wordpress.org/plugins/mailchimp-for-woocommerce/) is a plugin for WordPress, and that syncs e-commerce data between Mailchimp and WooCommerce. 

This wiki is designed to address advanced workflows and features available for developers, and also provide a path to resolving the most common issues we see in the forums.

Before getting started, verify you are using the most up-to-date [plugin version](https://wordpress.org/plugins/mailchimp-for-woocommerce/)](https://wordpress.org/plugins/mailchimp-for-woocommerce/).

### Issues
#### My store isn't syncing
* Your server might not have `WP CRON` enabled. Enable it or use the CLI option. [docs](https://github.com/mailchimp/mc-woocommerce/wiki/Advanced-Queue-Setup-In-CLI-mode)
* Your server is using a cache. REDIS, MEMCACHED etc. [docs](https://github.com/mailchimp/mc-woocommerce/wiki/Using-Caches)
* Your server might need to address shared hosting environment issues. [docs](https://github.com/mailchimp/mc-woocommerce/wiki/Configuration-for-outbound-IP-address)
* Your server might be getting blocked by the API gateway Akamai. [docs](https://github.com/mailchimp/mc-woocommerce/wiki/Troubleshooting-CURL-Errors)

#### The sync is taking a long time to complete
* For light traffic sites, WP CRON might not be triggered enough by normal traffic. [docs](https://github.com/mailchimp/mc-woocommerce/wiki/WP-CRON-scheduler)
* Using the CLI version is the recommended approach for any larger store. [docs](https://github.com/mailchimp/mc-woocommerce/wiki/Advanced-Queue-Setup-In-CLI-mode).
* High-volume stores should consider using the Action Scheduler's high volume option. [docs](https://actionscheduler.org/perf/).