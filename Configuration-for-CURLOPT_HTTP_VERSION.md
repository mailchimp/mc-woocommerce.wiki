### HTTP protocol version to use

In certain cases, your server may need to make use of a specific HTTP version with PHP CURL. The default is below, but you may choose any other [valid CURL setting](https://curl.haxx.se/libcurl/c/CURLOPT_HTTP_VERSION.html).

```
define('MAILCHIMP_USE_HTTP_VERSION', CURL_HTTP_VERSION_1_1);
```

You may define this in your `wp-config.php` file and it will automatically override the defaults that we've applied.