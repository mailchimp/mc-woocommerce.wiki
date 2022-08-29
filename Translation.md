WooCommerce for Mailchimp supports i18n (Internationalization and localization).

This method of translation involves making changes to what is called the POT files (Portable Object files). The POT file for a particular plugin gives the user the ability to translate every single string of text found in the plugin.

## How to translate via POT file?
1. Download an editor such as [Poedit](https://poedit.net/) which is a translation editor compatible with POT files.
1. Navigate to the WooCommerce for Mailchimp plugin languages directory
1. Download mailchimp-woocomerce.pot
1. Create a new translation in Poedit with mailchimp-woocommerce.pot
1. Once you click Create New Translation it will prompt you to open a catalog template, this will be the original mailchimp-woocommerce.pot file downloaded earlier.
1. Choose a language of the translation. This will open the file and you will now be able to translate any of the source text.
1. Save the file as mailchimp-woocomerce-(the translation ending) example: fr_CA Canada French would be mailchimp-woocomerce-fr_CA
1. Upload both the .po and .mo files to the languages directory of the plugin.
1. Change site language in WordPress to the desired Language

For more documentation on this subject, please visit the [WordPress Codex](https://developer.wordpress.org/plugins/internationalization/localization/).

***

## Using WPML

### 1. Add the XML config so WPML knows about this item.

```
<wpml-config>
    <admin-texts>
        <key name="mailchimp-woocommerce">
        <key name="newsletter_label"/></key>
    </admin-texts>
</wpml-config>
```

![step 1 wpml](https://woocommerce.mailchimpapp.com/img/screenshots/translations/wpml-string-translation-xml.png)


### 2. WPML manager will be aware of this option with the above XML file.

![step 2 wpml](https://woocommerce.mailchimpapp.com/img/screenshots/translations/wpml-string-translation.png)

### 3. Add the text and save it.

![step 3 wpml](https://woocommerce.mailchimpapp.com/img/screenshots/translations/wpml-string-translation-setup.png)

### 4. Find this section which will allow you to find the "saved option" from above.

![step 4 wpml](https://woocommerce.mailchimpapp.com/img/screenshots/translations/wpml-string-translation-2.png)

### 5. Save your new options in WPML

![step 5 wpml](https://woocommerce.mailchimpapp.com/img/screenshots/translations/wpml-string-translation-3.png)