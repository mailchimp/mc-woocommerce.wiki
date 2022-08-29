It is now possible to edit the member tags array using the `mailchimp_user_tags` filter.

When a user is being synced, by default, Mailchimp for Woocommerce adds to the member/customer any tag(s) configured on an Audience's settings page. If a developer wants to add or remove tags, it is possible to edit the tags array by adding code to themes or plugins, as follows.

Example 1: add one and remove one additional tag

```
function my_tags($tags, $email) {
    $new_tags =  array(
        array(
            'name' => '<<tag-to-add>>',
            'status' => 'active'
        ),
        array(
            'name' => '<<tag-to-remove>>',
            'status' => 'inactive'
        ),
    );
    return array_merge($tags, $new_tags);
}

add_filter('mailchimp_user_tags', 'my_tags', 10, 2);
```

Example 2: Remove one tag, previously added to the user

```
function my_tags($tags) {
        foreach ($tags as $tag) {
        if ($tag['name'] == '<<existing-tag-to-remove>>'){
            $tag['status'] = 'inactive';
        }    
    }
    return $tags;
}

add_filter('mailchimp_user_tags', 'my_tags', 10, 1);
```