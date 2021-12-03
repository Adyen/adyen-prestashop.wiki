Welcome to the adyen-prestashop wiki!

Our plugin for PrestaShop allows you to accept credit cards and local payment methods on your PrestaShop website.

You can find the Adyen Payment plugin for PrestaShop here or in [PrestaShop Marketplace](https://addons.prestashop.com/en/express-checkout-process/48042-adyen-the-payments-platform-built-for-growth.html)

# Features
* **Credit cards** – Accept credit card payments on your website and mobile application, without redirecting to an external website. Sensitive cardholder data is collected securely using our [Custom Card Component](https://docs.adyen.com/payment-methods/cards/custom-card-integration), which reduces your [PCI DSS-compliance](https://docs.adyen.com/get-started-with-adyen/payment-glossary#pci-compliance) requirements.
* [Dynamic 3D Secure 2 authentication](https://docs.adyen.com/risk-management/dynamic-3d-secure), including AVS checks.
* **Local payment methods** – Accept local payment methods including [iDEAL](https://docs.adyen.com/payment-methods/ideal), [Sofort](https://docs.adyen.com/payment-methods/sofort), [Klarna](https://docs.adyen.com/payment-methods/klarna), [giropay](https://docs.adyen.com/payment-methods/giropay), [Google Pay](https://docs.adyen.com/payment-methods/google-pay), and [many others](https://docs.adyen.com/plugins/supported-payment-methods).
* [Tokenization](https://docs.adyen.com/online-payments/tokenization) – Offer returning shoppers a faster checkout experience by saving their card details.
* **Revenue Protect** - Use our [risk management system](https://docs.adyen.com/get-started-with-adyen/payment-glossary#risk-management-revenueprotect) to identify and block fraudsters, while reducing friction for legitimate shoppers. You can either fully automate the risk management process, or add [manual review](https://docs.adyen.com/risk-management/case-management) for certain payments.** 

# Supported versions
`As of 31 December 2021 no bug fixes or new features will be released for PrestaShop 1.6.x.`

`After 31 December 2022, you will not be able to use our plugin with PrestaShop 1.6.x.`

This documentation reflects the latest version of the plugin. You can find the latest version on [GitHub](https://github.com/Adyen/adyen-prestashop/releases). Our plugin supports the following:

* PrestaShop version 1.7.0.0 or later.
* PrestaShop version 1.6.x (deprecated). Please reach out to your sales manager if you are using this version.

We cannot offer support if you are not using the default PrestaShop checkout.  We do not recommend customizing the plugin, because this could make it harder to upgrade and maintain your integration. If you decide to customize, we recommend that you:

* Keep track of the custom code added to your integration.
* Create an issue on [GitHub](https://github.com/Adyen/adyen-prestashop/releases) if you want to request a new feature for the plugin.


# Before you begin
Before you begin to integrate, make sure you have followed the [Get started with Adyen Guide](https://docs.adyen.com/get-started-with-adyen) to:

* Get an overview of the steps needed to accept live payments.
* Create your test account.
