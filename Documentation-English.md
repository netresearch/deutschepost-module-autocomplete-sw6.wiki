<span class="toc-anchor anchor-level-1" id="deutsche-post-direkt-datafactory-autocomplete-for-shopware-6"></span>
# Deutsche Post Direkt Datafactory Autocomplete for Shopware 6

The module *Datafactory Autocomplete* provides automated completion of billing and shipping addresses in Germany for customers in the shop frontend.

This document covers the **installation, configuration, and usage** of the module.

<span class="toc-anchor anchor-level-2" id="table-of-contents"></span>
## Table of Contents

<div class="toc">
<ul>
<li>
<a href="#table-of-contents">Table of Contents</a>
</li>
<li>
<a href="#requirements">Requirements</a>
<ul>
<li>
<a href="#shopware">Shopware</a>
</li>
<li>
<a href="#php">PHP</a>
</li>
<li>
<a href="#browser-support">Browser support</a>
</ul>
</li>
<li>
<a href="#hints-for-using-the-plugin">Hints for Using the Plugin</a>
<ul>
<li>
<a href="#login-credentials">Login Credentials</a>
</li>
<li>
<a href="#supported-countries">Supported Countries</a>
</li>
<li>
<a href="#data-protection-%2F-gdpr">Data Protection / GDPR</a>
</ul>
</li>
<li>
<a href="#installation-and-configuration">Installation and Configuration</a>
<ul>
<li>
<a href="#installation">Installation</a>
</li>
<li>
<a href="#plugin-configuration">Plugin Configuration</a>
</ul>
</li>
<li>
<a href="#plugin-usage">Plugin Usage</a>
<ul>
<li>
<a href="#address-inputs-during-checkout">Address Inputs During Checkout</a>
</li>
<li>
<a href="#address-input-in-the-customer-account-section">Address Input in the Customer Account Section</a>
</li>
<li>
<a href="#address-input-in-the-admin-panel">Address Input in the Admin Panel</a>
</ul>
</li>
<li>
<a href="#troubleshooting">Troubleshooting</a>
<ul>
<li>
<a href="#no-address-suggestions">No Address Suggestions</a>
</ul>
</li>
<li>
<a href="#uninstalling-the-plugin">Uninstalling the Plugin</a>
</li>
<li>
<a href="#technical-support">Technical Support</a>
</li>
</ul>
</div>

<span class="toc-anchor anchor-level-2" id="requirements"></span>
## Requirements

The following requirements must be met before installing the extension.

<span class="toc-anchor anchor-level-3" id="shopware"></span>
### Shopware

The following Shopware versions are supported:

* 6.1.0 or newer

<span class="toc-anchor anchor-level-3" id="php"></span>
### PHP

These PHP versions are supported:

* PHP 7.2+

Further information can also be found in these files inside the extension package / repository:

* `README.md`
* `composer.json`

If in doubt: the version information in the file *composer.json* supersedes any other information.

<span class="toc-anchor anchor-level-3" id="browser-support"></span>
### Browser support

The plugin supports common browsers in their latest versions. It might also work in older browser versions. However, this is not guaranteed.

The functionality in the shop frontend has been tested in the following desktop browsers:

* Chrome 69
* Firefox 62
* Edge 42
* IE 11
* Safari 11
* Opera 56

<span class="toc-anchor anchor-level-2" id="hints-for-using-the-plugin"></span>
## Hints for Using the Plugin

<span class="toc-anchor anchor-level-3" id="login-credentials"></span>
### Login Credentials

The plugin communicates with the service *Datafactory Autocomplete* by Deutsche Post Direkt. To use this service, login credentials are required. You must obtain valid credentials from Deutsche Post Direkt.

A new account can be registered via https://www.deutschepost.de/en/d/deutsche-post-direkt/addressfactory.html

<span class="toc-anchor anchor-level-3" id="supported-countries"></span>
### Supported Countries

Address autocompletion is only available for addresses in Germany.

We recommend setting the shop's default country to Germany so the address autocompletion is active by default.

If another country is chosen, then no autocomplete suggestions will be shown.

<span class="toc-anchor anchor-level-3" id="data-protection-%2F-gdpr"></span>
### Data Protection / GDPR

To facilitate address autocompletion, the customer's personal data (street, ZIP code, and city) are transmitted to Deutsche Post Direkt.

No additional information or metadata are stored in Shopware 6.

<span class="toc-anchor anchor-level-2" id="installation-and-configuration"></span>
## Installation and Configuration

<span class="toc-anchor anchor-level-3" id="installation"></span>
### Installation

Install the plugin according to the instructions from the file *README.md* which you can find in the plugin package. It is very important to follow all steps exactly as shown there. Do not skip any steps.

No database tables or fields are modified during installation.

<span class="toc-anchor anchor-level-3" id="plugin-configuration"></span>
### Plugin Configuration

The configuration in the Shopware 6 admin panel can be found here:

> Settings → System → Plugins → Deutsche Post Direkt Autocomplete

In this configuration section, the following settings can be made:

* *API User*: Enter the user name which you received from Deutsche Post Direkt, see [Login Credentials](#login-credentials).
* *API Password*: Enter the password for the above user.
* *Enable Address Autocompletion*: Select if the module should be active.
* *House number hint Active*: Select if the house number hint should be active.

The House number hint text can be maintained under

> Settings → System → Plugins

for the respective language. The snippet name is *postdirekt.autocomplete.housenumber_hint*.


The plugin does not have a sandbox mode. You need valid [login credentials](#login-credentials) to use this module.

<span class="toc-anchor anchor-level-2" id="plugin-usage"></span>
## Plugin Usage

<span class="toc-anchor anchor-level-3" id="address-inputs-during-checkout"></span>
### Address Inputs During Checkout

In the checkout, address autocompletion is available for *billing* and *shipping* addresses.

![screenshot](uploads/5bf4b97fedeb19b39f57c94a40981258/screenshot.png)

The following input fields are processed by the Datafactory Autocomplete module:

* Street
* Postal code (ZIP)
* City

As soon as sufficient data has been entered into one of the above fields, suggestions will be displayed from which the customer can choose. The other fields will then be filled in automatically (as far as possible).

The country has be set to Germany before entering data into the above fields. Otherwise, no autocompletion will happen. See also the notes about [supported countries](#supported-countries).

<span class="toc-anchor anchor-level-3" id="address-input-in-the-customer-account-section"></span>
### Address Input in the Customer Account Section

When editing *billing* or *shipping* addresses in the customer account section in the shop fronted, address autocompletion is available as well. The same conditions apply as for [address inputs during checkout](#address-inputs-during-checkout).

<span class="toc-anchor anchor-level-3" id="address-input-in-the-admin-panel"></span>
### Address Input in the Admin Panel

Address autocompletion is not available in the admin panel.

<span class="toc-anchor anchor-level-2" id="troubleshooting"></span>
## Troubleshooting

<span class="toc-anchor anchor-level-3" id="no-address-suggestions"></span>
### No Address Suggestions

If no address suggestions appear, check the following things:

* Is the plugin activated?
* Is the address country set to Germany?
* Are there problems with the login data? This can be checked in the browser console and in the error log.

<span class="toc-anchor anchor-level-2" id="uninstalling-the-plugin"></span>
## Uninstalling the Plugin

To uninstall the module, follow the steps described in the file *README.md* from the module package.

<span class="toc-anchor anchor-level-2" id="technical-support"></span>
## Technical Support

In case of questions or problems, please have a look at the Support Portal (FAQ) first:

[postdirekt.support.netresearch.de](http://postdirekt.support.netresearch.de/)

If the problem cannot be resolved, you can contact the support team via the Support Portal or by sending an email to <postdirekt.support@netresearch.de>.
