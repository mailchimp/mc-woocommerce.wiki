## Selecting the HTTP Protocol Version

At times, your server might require a specific HTTP protocol version when using PHP CURL. By default, `CURL_HTTP_VERSION_1_1` is used, but you have the option to select any valid CURL setting. Refer to the [CURL documentation](https://curl.haxx.se/libcurl/c/CURLOPT_HTTP_VERSION.html) for more information on valid settings.

To specify a different HTTP version, you need to define it in your `wp-config.php` file. For instance, you can use the following line of code:

```
define('MAILCHIMP_USE_HTTP_VERSION', CURL_HTTP_VERSION_1_1);

```

By adding this to your wp-config.php file, you will override the default setting that we've provided.