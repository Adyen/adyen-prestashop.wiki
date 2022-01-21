Welcome to the adyen-prestashop wiki!

Our plugin for PrestaShop allows you to accept credit cards and local payment methods on your PrestaShop website.

You can find the Adyen Payment plugin for PrestaShop here or in [PrestaShop Marketplace](https://addons.prestashop.com/en/express-checkout-process/48042-adyen-the-payments-platform-built-for-growth.html)

# Features
* **Credit cards** – Accept credit card payments on your website and mobile application, without redirecting to an external website. Sensitive cardholder data is collected securely using our [Custom Card Component](https://docs.adyen.com/payment-methods/cards/custom-card-integration), which reduces your [PCI DSS-compliance](https://docs.adyen.com/get-started-with-adyen/payment-glossary#pci-compliance) requirements.
* [Dynamic 3D Secure 2 authentication](https://docs.adyen.com/risk-management/dynamic-3d-secure), including AVS checks.
* **Local payment methods** – Accept local payment methods including [iDEAL](https://docs.adyen.com/payment-methods/ideal), [Sofort](https://docs.adyen.com/payment-methods/sofort), [Klarna](https://docs.adyen.com/payment-methods/klarna), [giropay](https://docs.adyen.com/payment-methods/giropay), [Google Pay](https://docs.adyen.com/payment-methods/google-pay), and [many others](https://docs.adyen.com/plugins/supported-payment-methods).
* [Tokenization](https://docs.adyen.com/online-payments/tokenization) – Offer returning shoppers a faster checkout experience by saving their card details.
* **Revenue Protect** - Use our [risk management system](https://docs.adyen.com/get-started-with-adyen/payment-glossary#risk-management-revenueprotect) to identify and block fraudsters, while reducing friction for legitimate shoppers. You can either fully automate the risk management process, or add [manual review](https://docs.adyen.com/risk-management/case-management) for certain payments.** 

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
