As a store owner, you may need to ignore certain products or orders from being pushed to Mailchimp. To prevent orders or products from being sent, the only requirement is to return `false` on these filters. The logic which will determine this outcome will be up to the developer. The filter has a single argument "id" of the resource being submitted.

```
function maybe_exclude_product_from_syncing( $product_id ): bool {
	// any logic you may need to perform based on the product ID
	// return false explicitly to ignore the job.
	return false;
}

function maybe_exclude_order_from_syncing( $order_id ): bool {
	// any logic you may need to perform based on the order ID
	// return false explicitly to ignore the job.
	return false;
}

add_filter( 'mailchimp_should_push_product', 'maybe_exclude_product_from_syncing', 10, 1 );
add_filter( 'mailchimp_should_push_order', 'maybe_exclude_order_from_syncing', 10, 1 );
```