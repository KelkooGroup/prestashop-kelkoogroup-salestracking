# Prestashop

Install Kelkoo Sales Tracking on PrestaShop 1.7, 8 or 9 with the official
**Kelkoo Group Sales Tracking** module: no theme or core file to edit, and
it survives theme changes and PrestaShop upgrades.

## Before you start

### Get your merchantId

See [How To get your merchantId](https://docs.kelkoogroup.com/for-advertisers/kelkoo-sales-tracking/reference-configuration/how-to-get-your-merchantid).

### Remove previous installations

If your shop already sends sales to Kelkoo (a previous module, or tags
pasted in `head.tpl`, `OrderConfirmationController.php` or
`order-confirmation-table.tpl`), remove them first: otherwise every sale is
sent twice. See [Remove Previous Installations of Kelkoo Sales Tracking](https://docs.kelkoogroup.com/for-advertisers/kelkoo-sales-tracking/reference-configuration/remove-previous-installations-of-kelkoo-sales-tracking)
for what to look for.

## Install the module

1. Download the latest module release: https://github.com/KelkooGroup/prestashop-kelkoogroup-salestracking/releases/
2. In your PrestaShop back office, go to **Modules > Module Manager** and
   click **Upload a module**.
3. Drop the downloaded zip file. PrestaShop installs the module; it then
   appears in **Modules > Advertising & Marketing** as
   **Kelkoo Group Sales Tracking**.

## Configure the module

Click **Configure** on the module:

- **Merchant Identifier**: your merchantId (digits only).
- **Country**: optional, the 2-letter code of the country your products are
  listed on Kelkoo for (fr, de, es, it, nl, uk...).

Click **Save**. Sales are tracked from the next order on.

### Running several campaigns, in several countries, or on several websites?

One row is enough even if you run several campaigns with Kelkoo: use any of
your Merchant IDs, Kelkoo matches each sale to the right campaign regardless
of which one you send.

If you operate more than one website, install the module separately on each
one, using a Merchant ID that belongs to that website. acme.com and acme.fr
are the same website for Kelkoo; acme.com and safe.com are two different
websites.

## What the module sends

- **Lead tag**, on every page of your shop: remembers that the visitor came
  from Kelkoo.
- **Conversion tag**, on the order confirmation page, and the same sale sent
  **server to server** from your shop, so it is still tracked when the
  visitor's browser blocks the conversion tag.

Each sale includes the order id, the amount paid (tax and shipping
included), the basket (product reference, name, unit price and quantity)
and the optional fields described in [Why these optional fields matter](https://docs.kelkoogroup.com/for-advertisers/kelkoo-sales-tracking/reference-configuration/how-kelkoo-sales-tracking-automatically-reads-your-google-analytics-data-layer#Why-these-optional-fields-matter):
currency, VAT amount, shipping cost, discount amount, voucher codes and
whether the customer already ordered on your shop (not sent for guest
checkouts). There is nothing to fill in.

A sale is sent once, even if the customer reloads the confirmation page.
When PrestaShop splits a cart into several orders (for instance one per
carrier), the sale covers all of them.

## Configure your Consent Management Platform (CMP)

Kelkoo Sales Tracking relies on two tags with different consent
requirements:

- the **Lead Tag** (`https://s.kk-resources.com/leadtag.js`) must be gated
  behind user consent: declare it as an advertising script in your CMP;
- the **Conversion Tag** (`https://s.kk-resources.com/ks.js`) should not be
  blocked by a missing consent signal, or your sales will be
  under-reported. Block the lead tag by its full URL, never the whole
  `s.kk-resources.com` domain.

See [Configuring Consent Management (CMP)](https://docs.kelkoogroup.com/for-advertisers/kelkoo-sales-tracking/reference-configuration/configuring-consent-management-cmp) for full setup and
verification instructions.

## Test your integration

Place a test order, then check [Test your Kelkoo Sales Tracking setup](https://docs.kelkoogroup.com/for-advertisers/kelkoo-sales-tracking/testing-troubleshooting/test-your-kelkoo-sales-tracking-setup).

## Uninstall

In **Modules > Module Manager**, uninstall **Kelkoo Group Sales Tracking**.
It removes its settings and stops sending sales.
