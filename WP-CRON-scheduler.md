Some sites with less traffic might need to configure a cron job that runs every minute in order to simulate traffic on the server to activate the WP CRON scheduled events. You may do so by adding the following to your CPanel or CRONTAB, which ever your host allows.

`*/1 * * * * wget -q -O - https://site.com/wp-cron.php?doing_wp_cron`

By doing this, the background jobs which the Action Scheduler will be trying to complete will be able to trigger these background jobs all day regardless of your site traffic. This goes much further beyond our plugin, but it's a recommended approach because the Action Scheduler needs to be triggered by normal site traffic in regular mode.

You may also consider using the CLI version which is known to be much more performant. [instructions here](https://github.com/mailchimp/mc-woocommerce/wiki/Advanced-Queue-Setup-In-CLI-mode)