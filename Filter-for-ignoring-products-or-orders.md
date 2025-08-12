Welcome to the guide on using filters to ignore certain products or orders in the MailChimp for WooCommerce Integration. This guide will help you understand how to prevent specific products or orders from being pushed to MailChimp.

## Overview

### Functionality

As a store owner, you may need to exclude certain products or orders from being synced to MailChimp. To achieve this, you can use filters that return false for the products or orders you want to ignore. The logic to determine which products or orders to ignore is up to you, the developer. The filter has a single argument "id" of the resource being submitted.

## Code Examples

### Ignoring a Product

Here's an example of how to ignore a specific product:

```php
function maybe_exclude_product_from_syncing( $product_id ): bool {
    // any logic you may need to perform based on the product ID
    // return false explicitly to ignore the job.
    return false;
}
add_filter( 'mailchimp_should_push_product', 'maybe_exclude_product_from_syncing', 10, 1 );
```

### Ignoring a Product Variant

Here's an example of how to igore a specific product variant:

```php
function maybe_exclude_product_variant_from_syncing( $variant_id ): bool {
    // any logic you may need to perform based on the product variant ID
    // return false explicitly to ignore the job.
    return false;
}
add_filter( 'mailchimp_should_push_product_variations', 'maybe_exclude_product_variant_from_syncing', 10, 1 );
```

### Ignoring an Order

Here's an example of how to ignore a specific order:

```php
function maybe_exclude_order_from_syncing( $order_id ): bool {
    // any logic you may need to perform based on the order ID
    // return false explicitly to ignore the job.
    return false;
}
add_filter( 'mailchimp_should_push_order', 'maybe_exclude_order_from_syncing', 10, 1 );
```