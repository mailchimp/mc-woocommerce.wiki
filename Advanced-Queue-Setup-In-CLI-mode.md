To optimize the performance of your Mailchimp integration we recommended running the queue in CLI mode.

## Preparing
Since version v2.3, we changed the queue processing system to Action Scheduler (http://actionscheduler.org), rendering some of our old functions obsolete. If you are using one of the following constants on your wp-config.php file, you should remove them:

* `DISABLE_WP_HTTP_WORKER`
* `MAILCHIMP_USE_CURL`
* `MAILCHIMP_REST_LOCALHOST`
* `MAILCHIMP_REST_IP`
* `MAILCHIMP_DISABLE_QUEUE`

## Running

You have 2 options to run the queue process using a cronjob command:

1. On a cron schedule every minute: `* * * * * /usr/bin/wp --url=http://yourdomain.com --path=/full/path/to/install/ action-scheduler run --group="mc-woocommerce"`
2. Using a process manager like Monit or Supervisord: `/usr/bin/wp --url=http://yourdomain.com --path=/full/path/to/install/ run --group="mc-woocommerce"`

## Advanced

For advanced usage of Mailchimp for Woocommerce/Action Scheduler CLI, please refer to https://actionscheduler.org/wp-cli/. Please Note: Always use the `--group` option: `--group="mc-woocommerce"`

## Legacy versions (Prior to v2.3)
To optimize the performance of your Mailchimp integration we recommended running the queue in CLI mode. First define a constant in your config file define('DISABLE_WP_HTTP_WORKER', true); You have 2 options to run this process:

1. On a cron schedule every minute: `* * * * * /usr/bin/wp --url=http://yourdomain.com --path=/full/path/to/install/ queue listen`
2. Using a process manager like Monit or Supervisord: `/usr/bin/wp --url=http://yourdomain.com --path=/full/path/to/install/ queue listen`

