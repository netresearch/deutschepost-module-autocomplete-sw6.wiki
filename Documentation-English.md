# Deutsche Post Direkt Datafactory Autocomplete for Shopware 6

The module Datafactory Autocomplete provides automated completion of billing and shipping addresses in Germany for the customer in the shop frontend.

This document covers the *installation, configuration, and usage* of the plugin.

### Shopware 6

The following Shopware 6 versions are supported:

* 6.1.0 or newer

### PHP

These PHP versions are supported by the plugin:

* PHP 7.2+
* PHP 7.3+

Further information can also be found in these files inside the extension package / repository:

* `README.md`
* `composer.json`

If in doubt: the version information in the file *composer.json* supersedes any other information.

### Browser support

The plugin supports common browsers in their latest versions. It might also work in older browser versions, however this is not guaranteed.

The functionality in the shop frontend has been tested in the following desktop browsers:

* Chrome 69
* Firefox 62
* Edge 42
* IE 11
* Safari 11
* Opera 56

## Hints for using the module

### Login data

The plugin communicates with the service *Datafactory Autocomplete* by Deutsche Post Direkt. To use this service, login data are required which you get from Deutsche Post Direkt.

Further information at https://www.deutschepost.de/en/d/deutsche-post-direkt/addressfactory.html

### Supported countries

The address completion is only available for addresses in Germany.

We recommend setting the shop's default country to Germany so the customer doesn't have to select the country in the shop frontend.

### Data protection / GDPR

For address completion, the customer's personal data (street, ZIP code, city) are transmitted to Deutsche Post Direkt. This is necessary for the module to function. According to the GDPR, the merchant needs the agreement from the customer to process the data, e.g. via the shop's terms and conditions.

No additional information or metadata are stored in Magento® 2, only the customer address entered in the shop frontend.

## Installation and configuration

### Installation

Install the module according to the instructions from the file *README.md* which you can find in the module package. It is very important to follow all steps exactly as shown there. Do not skip any steps.

No database tables or fields are modified during installation, because the module does not save any additional data.

### Plugin configuration

The configuration in the Magento® 2 admin panel can be found here:

> Settings → System → Plugins → Deutsche Post Direkt Autocomplete

In this configuration section, the following settings can be made:

* *Api User*: Enter the username which you received from Deutsche Post Direkt, see [Login data](#login-data).
* *Api Password*: Enter the password for the above user.
* *Enable Address autocompletion*: Select if the module should be activated.
* *Logging*: If enabled, the communication with *Datafactory Autocomplete* will be logged in `var/log/postdirekt_autocomplete.log`.

The plugin does not have a sandbox mode. You need [Login data](#login-data) in any case.

![screenshot](uploads/5bf4b97fedeb19b39f57c94a40981258/screenshot.png)

These input fields are auto-completed by the Datafactory Autocomplete module:

* Street
* Postal code (ZIP)
* City

As soon as sufficient data has been entered into one of the above fields, suggestions will be displayed from which the customer can chose. The other fields will then be filled in automatically (as far
as possible).

The country has be set to Germany before entering data into the above fields. Otherwise, no auto-completion will happen. See also the notes about [Supported countries](#supported-countries).

### Address input in the customer account

When editing billing or shipping addresses in the customer account (shop fronted), the address completion is also available. The same conditions apply as for a [Checkout order](#checkout-order).

### Address input in the Shopware 6 admin panel

Address completion is not available in the admin panel.

## Troubleshooting

## No address suggestions

If no address suggestions appear, check the following things:

* Is the plugin enabled?
* Is the address country set to Germany?
* Are there problems with the login data? This can be checked in the browser console and in the log.

### Uninstalling the module

To uninstall the module, follow the steps described in the file *README.md* from
the module package.

## Technical support

In case of questions or problems, please have a look at the Support Portal (FAQ) first:
http://postdirekt.support.netresearch.de/

If the problem cannot be resolved, you can contact the support team via the Support Portal or by sending
an email to <postdirekt.support@netresearch.de>
