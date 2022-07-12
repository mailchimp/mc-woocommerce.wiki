## Background 

Many hosts that use CPANEL or WHM etc. have 2 IP addresses. PHP CURL uses the first known IP, and this feature allows developers to specify the IP address used to communicate with Akamai. 

Users that have dedicated IPs, but still are being blocked by Akamai, will need to add a constant to the wp-config.php file:

`define('MAILCHIMP_USE_OUTBOUND_IP', 'domain.ip.address')`

When the IP is defined, the plugin will bind that outbound IP to the API requests.

#### ** If you're seeing a CURL bind error you can try this **

`define( ‘MAILCHIMP_USE_OUTBOUND_IP’, false );`

If neither of these options work, you may need to consult with your web host or IT department to make sure that your IP address for your domain is configured properly on the network interface.



