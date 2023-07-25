# Translation

Welcome to the guide on Translation in the MailChimp for WooCommerce Integration. This guide will help you understand how to translate the plugin using i18n (Internationalization and localization) and the POT files (Portable Object files).

## Overview
### Functionality

The MailChimp for WooCommerce plugin supports i18n. This allows you to translate every single string of text found in the plugin using the POT file.

## Translation via POT File
### Steps
1. Download a translation editor compatible with POT files, such as Poedit.
1. Navigate to the WooCommerce for MailChimp plugin languages directory.
1. Download `mailchimp-woocommerce.pot`.
1. Create a new translation in Poedit with `mailchimp-woocommerce.pot`.
1. Choose a language for the translation. You can now translate any of the source text.
1. Save the file as `mailchimp-woocommerce-(the translation ending)`. For example, for Canada French, it would be mailchimp-woocommerce-fr_CA.
1. Upload both the `.po` and `.mo` files to the languages directory of the plugin.
1. Change the site language in WordPress to the desired language.
1. For more information on this subject, please visit the [WordPress Codex](https://codex.wordpress.org/).

## Using WPML
### Steps

1. Add the XML config so WPML knows about this item.

```
<wpml-config>
    <admin-texts>
        <key name="mailchimp-woocommerce">
        <key name="newsletter_label"/></key>
    </admin-texts>
</wpml-config>
```

![step 1 wpml](https://woocommerce.mailchimpapp.com/img/screenshots/translations/wpml-string-translation-xml.png)


2. WPML manager will be aware of this option with the above XML file.

![step 2 wpml](https://woocommerce.mailchimpapp.com/img/screenshots/translations/wpml-string-translation.png)

3. Add the text and save it.

![step 3 wpml](https://woocommerce.mailchimpapp.com/img/screenshots/translations/wpml-string-translation-setup.png)

4. Find this section which will allow you to find the "saved option" from above.

![step 4 wpml](https://woocommerce.mailchimpapp.com/img/screenshots/translations/wpml-string-translation-2.png)

5. Save your new options in WPML

![step 5 wpml](https://woocommerce.mailchimpapp.com/img/screenshots/translations/wpml-string-translation-3.png)