# Shopify Customer Privacy API Tag for Google Tag Manager Web

The **Shopify Customer Privacy API Tag** for Google Tag Manager Web allows you to set customer consent choices on your Shopify store by interacting with Shopify's [Customer Privacy API](https://shopify.dev/docs/api/customer-privacy). The tag is useful when your consent banner does not integrate with Shopify Consent Management.

It helps you synchronize consent states to Shopify, ensuring that tracking behavior aligns with user preferences for analytics, marketing, and personalization.

## How to use the Shopify Customer Privacy API Tag

1.  Add the **Shopify Customer Privacy API Tag** from the GTM Template Gallery to your Web container.
2.  Create a new tag and select "Shopify Customer Privacy API".
3.  Configure the tag settings based on your consent management setup.

### Consent Settings

You can set the consent source in two ways:

*   **Google Consent Mode**: Maps the consent status from Google's consent types (e.g., `analytics_storage`, `ad_storage`) to Shopify's consent properties (`analytics`, `marketing`, `preferences`).
*   **Manual**: Manually define the consent status for each Shopify consent property as `"granted"`, `"true"` or `true`. Everything else will be considered `"denied"`.

#### Sale of Data Consent

The optional **Sale of Data Consent** field sets Shopify's `sale_of_data` purpose, which allows or blocks the sale or sharing of customer data with third parties. Shopify enforces it separately from the other purposes. If you leave the field `(not set)`, or its value is empty, `undefined` or `null`, the tag does not send it.

Shopify recommends setting it only from an opt-out flow the customer starts, such as a "Do not sell or share my personal information" link, and not from a banner shown on page load. In opt-out regions Shopify honors the Global Privacy Control (GPC) signal automatically, and the tag cannot override it.

### Metafields

You can save custom data to the Shopify Customer Privacy API using [metafields](https://shopify.dev/docs/api/customer-privacy#metafields).

### Custom Storefront (Headless) Settings

If you are using a [custom storefront (headless commerce)](https://shopify.dev/docs/api/customer-privacy#custom-storefronts), you must provide the following details to ensure the API functions correctly:

* **Checkout Root Domain**: The domain of your checkout page (e.g., `checkout.example.com`).
* **Storefront Root Domain**: The domain of your custom storefront (e.g., `example.com`).
* **Storefront API Access Token**: Your public Storefront API access token.

## How the tag loads the API

If `window.Shopify.customerPrivacy` is already on the page, the tag uses it as it is. Otherwise, the tag loads version `1.0` of the API with `Shopify.loadFeatures`.

Shopify loads only one version of the API per page. Other storefront scripts can still request version `0.1`. On a test store, a Shopify app embed and a consent banner both did. The first script to ask decides the version. Every later request for a different version gets an error such as `consent-tracking-api@0.1 has already been loaded at version 1.0`. This means:

* If the tag loads `1.0` before those scripts run, their `0.1` requests fail, which can stop a consent banner or app embed from working.
* If a script is still loading `0.1` when the tag fires, the tag's `1.0` request fails and the tag reports a failure.

To avoid both cases, fire the tag after the store's own scripts have loaded the API, for example on a Window Loaded trigger or on the consent event your banner pushes.

The tag also reports a failure when Shopify returns an error while saving the consent. Tag sequencing that waits for this tag to succeed then continues only after Shopify saved the consent.

## Useful Resources
* [Shopify Customer Privacy API](https://shopify.dev/docs/api/customer-privacy)

## Open Source

Initial development was done by [Lars Friis](https://www.linkedin.com/in/lars-friis/).

The **Shopify Customer Privacy API Tag for GTM Web** is developed and maintained by the [Stape Team](https://stape.io/) under the Apache 2.0 license.

### GTM Gallery Status
🟢 [Listed](https://tagmanager.google.com/gallery/#/owners/stape-io/templates/shopify-customer-privacy-tag)
