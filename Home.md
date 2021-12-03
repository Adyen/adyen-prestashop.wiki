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

# Pages
1. [Installation and setup](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup)
   * [Step 1: Install the plugin](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#step-1-install-the-plugin)
      * [Download from PrestaShop Marketplace](https://github.com/Adyen/adyen-prestashop/wiki/Option-1:-Download-from-PrestaShop-Marketplace)
      * [Download from GitHub](https://github.com/Adyen/adyen-prestashop/wiki/Option-2:-Download-from-GitHub)
      * [Install with Composer](https://github.com/Adyen/adyen-prestashop/wiki/Option-3:-Install-with-Composer)
   * [Step 2: Generate an API key](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#step-2-generate-an-api-key)
   * [Step 3: Generate a client key](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#step-3-generate-a-client-key)
   * [Step 4: Set up notifications](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#step-4-set-up-notifications)
   * [Step 5: Set up the plugin in PrestaShop back office](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#step-5-set-up-the-plugin-in-prestashop-back-office)
      * [Set up translations](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#set-up-translations)
   * [Step 6: Set up payment methods](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#step-6-set-up-payment-methods)      
      * [Set up Buy Now Pay Later payment methods](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#set-up-buy-now-pay-later-payment-methods)
         * [Labels](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#labels)
      * [Set up Apple Pay](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#set-up-apple-pay)
    * [Step 7: Set up a cron job](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#step-7-set-up-a-cron-job)
    * [Step 8 (optional): Validating the plugin](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#step-8-optional-validating-the-plugin)
    * [Step 9: Make test payments](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#step-9-make-test-payments)
      * [Refund an order](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#refund-an-order)
         * [Standard refund](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#standard-refund)
         * [Partial refund](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#partial-refund)
      * [Shopper emails](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#shopper-emails)
         * [PrestaShop version 1.6](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#prestashop-version-16)
         * [Send an email when the order status has changed](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#send-an-email-when-the-order-status-has-changed)
         * [Customize the text in an email](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#customize-the-text-in-an-email)
2. [Updating from a version earlier than 2.1.0](https://github.com/Adyen/adyen-prestashop/wiki/Updating-from-a-version-earlier-than-2.1.0)
3. [Reinstalling the plugin](https://github.com/Adyen/adyen-prestashop/wiki/Reinstalling-the-plugin)
4. [Logs](https://github.com/Adyen/adyen-prestashop/wiki/Logs)
    * [Downloading the logs](https://github.com/Adyen/adyen-prestashop/wiki/Logs#downloading-the-logs)
    * [Finding the logs](https://github.com/Adyen/adyen-prestashop/wiki/Logs#finding-the-logs)
5. [Go-live checklist](https://github.com/Adyen/adyen-prestashop/wiki/Go-live-checklist)
6. [Upgrade the Plugin](https://github.com/Adyen/adyen-prestashop/wiki/Upgrade-the-Plugin)
7. [Troubleshooting](https://github.com/Adyen/adyen-prestashop/wiki/Troubleshooting)