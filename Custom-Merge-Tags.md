**Please consult a developer if you are not comfortable editing and writing PHP code yourself.**

Here, we give an **EXAMPLE** of how someone could add a custom merge tag into Mailchimp by extending our plugin's capabilities. 

The data format for some MC merge tags has validations to consider. In the case of a phone number, it has to be a string. The way to cast a property to a string in PHP is: `(string) $whatever_variable;`.

Please keep in mind that `get_user_birthday` is NOT a real filter, but is meant to show you a very quick example of how to add dynamic data to your Mailchimp Audience. You may add as many merge tags as your list is configured to use. 

## BIRTHDAY

```
function custom_user_merge_tags($merge_vars, $user) {

       // the date format needs to MATCH the Mailchimp date format otherwise it will fail.
       $mailchimp_date_format = "m/d";

       // this is an imaginary filter, but let's assume that it returns a date like "2019-09-16"
       //$user_birthday = apply_filters('get_user_birthday', $user);

       // assign the correct merge tag name, yours may be different.
       //$merge_vars['BDAY'] = date($mailchimp_date_format, strtotime($user_birthday));

       // return the merge tag array to be submitted.
       return $merge_vars;
}

add_filter('mailchimp_sync_user_mergetags', 'custom_user_merge_tags', 100, 2);
```

