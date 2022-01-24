Welcome to the adyen-prestashop wiki!

Our plugin for PrestaShop allows you to accept credit cards and local payment methods on your PrestaShop website.

You can find the Adyen Payment plugin for PrestaShop here or in [PrestaShop Marketplace](https://addons.prestashop.com/en/express-checkout-process/48042-adyen-the-payments-platform-built-for-growth.html)

# Supported Features & Local Payment Methods (LPM)

**The Adyen Prestashop plugin supports the following LPMs:**

American Express, Bancontact(via the card component), CARNET, Cartes Bancaires, China UnionPay, Diners, Discover, Elo, Hipercard, JCB, Maestro, Mastercard, Troy, Visa, Multibanco, SEPA Direct Debit, BLIK, iDEAL, Interac Online, Sofort, Klarna - Pay now, Trustly, 3x 4x Oney, Afterpay, Klarna - Pay later, Klarna - Pay over time, Gift Cards, Apple Pay, Google Pay, PayPal.

| Feature | Support |
| -------------    | ----------- |
| **Integration Supported** |
| Cards Integration | [Checkout API (component)](https://docs.adyen.com/online-payments/web-components#how-it-works) |
| LPM Integration | [Checkout API (component)](https://docs.adyen.com/online-payments/web-components#how-it-works) |
| [Pay by link](https://docs.adyen.com/unified-commerce/pay-by-link) | No |
| [POS Integration](https://docs.adyen.com/point-of-sale) | No |
| [Gift Cards](https://docs.adyen.com/payment-methods/gift-cards) | Checkout API - fallback to HPP |
| [**Tokenization**](https://docs.adyen.com/online-payments/tokenization) |
| Tokenize card details for one-off | No |
| Tokenize local payment methods for one-off | No |
| Subscriptions | Checkout API - fallback to HPP |
| Card Installments | No |
| **Payment & order management** |
| [Cancel](https://docs.adyen.com/api-explorer/#/CheckoutService/v68/post/cancels) | No |
| [Full capture](https://docs.adyen.com/issuing/payment-stages#captures) | Yes |
| [Partial capture](https://docs.adyen.com/online-payments/capture#partial-capture) | No |
| [Multiple partial capture](https://docs.adyen.com/online-payments/capture#multiple-partial-captures) | No |
| [Auto capture](https://docs.adyen.com/online-payments/capture#automatic-capture) | Yes |
| [Manual capture](https://docs.adyen.com/online-payments/capture#manual-capture) | No |
| **Authorization** |
| [Level 2/3 data sending](https://docs.adyen.com/payment-methods/cards/send-additional-data-for-cards) | Yes |
| [Zero-value auth](https://docs.adyen.com/get-started-with-adyen/payment-glossary#zero-value-auth) | No |
| **[Revenue Protect](https://docs.adyen.com/get-started-with-adyen/payment-glossary#risk-management-revenueprotect)**  |
| [3D Secure 1](https://docs.adyen.com/online-payments/3d-secure) | Yes |
| [3D Secure 2.0](https://docs.adyen.com/online-payments/3d-secure#authentication-flows) | Yes |
| Order Status updated when in manual review | No |
| Show [risk score](https://docs.adyen.com/risk-management#risk-rules) in order payment information | No | 
| **[Refunds](https://docs.adyen.com/issuing/payment-stages#refunds)** |
| Full Refunds | Yes |
| Partial Refunds | No |
| Refunds Available from the Customer Area only | No |
| **Other/Additional** |
| [MOTO (mail order, telephone order)](https://docs.adyen.com/get-started-with-adyen/payment-glossary#mail-ordertelephone-order-moto) | No |
| Include open invoice data into request | Yes |



# Supported versions


This documentation reflects the latest version of the plugin. You can find the latest version on [GitHub](https://github.com/Adyen/adyen-prestashop/releases). Our plugin supports the following:

* PrestaShop version 1.7.0.0 or later.
* Please reach out to your sales manager if you are using version 1.6.

We cannot offer support if you are not using the default PrestaShop checkout.  We do not recommend customizing the plugin, because this could make it harder to upgrade and maintain your integration. If you decide to customize, we recommend that you:

* Keep track of the custom code added to your integration.
* Create an issue on [GitHub](https://github.com/Adyen/adyen-prestashop/releases) if you want to request a new feature for the plugin.


# Before you begin
Before you begin to integrate, make sure you have followed the [Get started with Adyen Guide](https://docs.adyen.com/get-started-with-adyen) to:

* Get an overview of the steps needed to accept live payments.
* Create your test account.
