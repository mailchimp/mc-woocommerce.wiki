#### We provide a developer filter to check whether or not the script should be loaded 

The addition of this filter was in response to support requests that would like to filter the Mailchimp script to only load on certain pages of the site. 

##### Usage
```
function mailchimp_should_add_script_on_this_page($merge_vars, $user) {
    return true;
}

add_filter('mailchimp_add_inline_footer_script', 'mailchimp_should_add_script_on_this_page');
```

##### Please note:

1. `return true;` means the script will be loaded.
2. `return false;` means the script will **NOT** be loaded.
3. You must determine whether or not the script should load through your custom function. We do not make any assumptions, The default value is `true`.