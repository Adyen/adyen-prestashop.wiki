Welcome to the adyen-prestashop wiki!

Our plugin for PrestaShop allows you to accept credit cards and local payment methods on your PrestaShop website.

You can find the Adyen Payment plugin for PrestaShop here or in [PrestaShop Marketplace](https://addons.prestashop.com/en/express-checkout-process/48042-adyen-the-payments-platform-built-for-growth.html)

# Features
* **Credit cards** – Accept credit card payments on your website and mobile application, without redirecting to an external website. Sensitive cardholder data is collected securely using our Custom Card Component, which reduces your PCI DSS-compliance requirements.
* Dynamic 3D Secure 2 authentication, including AVS checks.
* **Local payment methods** – Accept local payment methods including iDEAL, Sofort, Klarna, giropay, Google Pay, and many others.
* Tokenization – Offer returning shoppers a faster checkout experience by saving their card details.
* **Revenue Protect** - Use our risk management system to identify and block fraudsters, while reducing friction for legitimate shoppers. You can either fully automate the risk management process, or add manual review for certain payments.* * 

# Supported versions
`As of 31 December 2021 no bug fixes or new features will be released for PrestaShop 1.6.x.`

`After 31 December 2022, you will not be able to use our plugin with PrestaShop 1.6.x.`

This documentation reflects the latest version of the plugin. You can find the latest version on GitHub. Our plugin supports the following:

* PrestaShop version 1.7.0.0 or later.
* PrestaShop version 1.6.x (deprecated). Please reach out to your sales manager if you are using this version.
We do not recommend customizing the plugin, because this could make it harder to upgrade and maintain your integration. If you decide to customize, we recommend that you:

* Contact our Support Team to inform us, so that we can offer you better support in the future.
* Keep track of the custom code added to your integration.

# Before you begin
Before you begin to integrate, make sure you have followed the Get started with Adyen guide to:

* Get an overview of the steps needed to accept live payments.
* Create your test account.

# Step 1: Install the plugin
You have the following options for installing the plugin:

* Download from PrestaShop Marketplace: This is the easiest option, however it's only available if you're in France or Spain.
* Download from GitHub: The easiest option if you're not in France or Spain.
* Install with Composer: An advanced option only recommended for developers.

# Step 2: Generate an API key
For authenticating API requests from PrestaShop, you need to provide an API key.

To generate an API key for your test environment:

1. Log in to your Customer Area.
2. Go to **Developers** > **API credentials**, and select the credential username for your integration, for example ws@Company.TestCompany.
3. Under Authentication, select Generate New API Key.
4. Copy and securely store the API key in your system — you won't be able to restore it later.
5. If your API key is lost or compromised, you need to generate a new one.
6. Select **Save** at the bottom of the page.

To get an API key for your live environment, follow the same steps in your live Customer Area.

You will need to add the test and live API keys in the PrestaShop back office as described in Step 5.

# Step 3: Generate a client key

The plugin needs the client key to show the input fields for card details.

The client key is linked to one or more **allowed origins** — the domains from which we expect to get your client-side requests. For example, if you're collecting shopper's payment information at: https://example.org/checkout, you would need to link the domain https://example.org as an allowed origin to your client key.

To generate a client key:

1. Log in to your Customer Area.
2. Go to **Developers** > **API credentials**, and select the credential username for your integration, for example **ws@Company.TestCompany**.
3. Add your domains under **Allowed origins**. These are the domains from which you will be sending your client-side requests.
4. Under **Authentication**, select **Generate New Client Key**.
5. Select **Save** at the bottom of the page.

You now have a client key for your test environment. To get a client key for your live environment, follow the same steps in your live Customer Area.

You will need to copy the test and live client keys and add them in the PrestaShop back office as described in Step 5.

# Step 4: Set up notifications

Adyen uses notification webhooks to let your PrestaShop platform know whether the payment was successful, and to move the order to the next phase or cancel it. In this way, you are always informed of payment status changes, even with payment methods where the shopper completes the payment after they leave your online store.

To set up notifications in your Adyen account:

1. Log in to your Customer Area with your company-level account.
2. Go to **Developers > Webhooks.**
3. In the upper-right corner, select the **+ Webhook **button.
4. Next to **Standard notification**, select **Add**. 
5. Under **Transport**:
* At URL enter your website URL followed by module/adyenofficial/Notifications.
* Select the **Active** check box.
* Set **Method** to JSON.
6. Under **Authentication**:
* Enter your **User Name** and **Password** for basic authentication.
* Add these authentication credentials in your PrestaShop back office as described in Step 5.
7. Under **Additional Settings**:
* Select **Generate new HMAC key.**
* Securely store the HMAC key in your system.
* Add the HMAC Key in your PrestaShop back office as described in Step 5.
8. Select **Save Configuration.**
Contact our Support Team to enable **OFFER_CLOSED** notifications as part of your standard notifications.

# Step 5: Set up the plugin in PrestaShop back office

In your PrestaShop back office, go to:
* **Modules and Services** if you are using version 1.6.
* **Modules > Module Manager** if you are using version.
In the **Payment** section, find **Adyen** and select **Configure**.
Fill out the following fields:

| **Field**  | **Description** |
| ------------- | ------------- |
| Merchant Account  | Name of your Adyen merchant account for which the payments will be processed.  |
| Test/Production Mode	 | Select whether you want to use test or production (live) mode.  |
| Notification Username	 | This can be any username, as long as it matches the username for basic authentication that you entered in your Adyen Customer Area.  |
| Notification Password | This can be any password, as long as it matches the password for basic authentication that you entered in your Adyen Customer Area.  |
| HMAC key for notifications	 | This is the HMAC key that you generated in your Adyen Customer Area.  |
| Secure token for cron job	 | A token generated when you installed the plugin. This secures your endpoint. Underneath we show your website URL with the token attached. You need this URL plus token when you set up a cron job for processing notifications. In case you want to regenerate the token, delete the current token from the text box and save the configuration with an empty value. This will generate a new token.  |
| Process notifications upon receiving them	|When you enable this feature, the plugin processes queued notifications after receiving them. Alternatively, you can set up a cron job.|
| API key for Test	 |	The API key from your test Customer Area.|
| API key for Live	 |The API key from your live Customer Area. |
| Client key for Test	 |	The client key from your test Customer Area.|
| Client key for Live	 |The client key from your live Customer Area.|
| Live endpoint prefix		 |The URL prefix **[random]-[company name]** from your live Customer Area > **Developers > API URLs.** For more information, refer to Checkout endpoints.|
| Enable stored payment methods	 |Enable if you want shoppers to be able to store and use their payment details during checkout for payment methods that support one click payments.|
|Apple Pay merchant name| Name of your Adyen merchant account for which the payments will be processed.|
|Apple Pay merchant identifier	| The **Authorisation MID** value. For test, this is in your test Customer Area ** > Payment methods > Apple Pay.** For production (live), this is in your live Customer Area **> Payment methods > Apple Pay.** |	
| Google Pay gateway merchant ID| Name of your Adyen merchant account for which the payments will be processed.|
|Google Pay merchant identifier	| The **Authorisation MID ** value in your live Customer Area **> Payment methods > Google Pay.** When testing, you can use any value.|
| Collapsable payment display	| Only available in PrestaShop version 1.6. Enable if you want the payment methods to be rendered in a collapsable section during checkout. |
| Adyen checkout styling| Enable to include the default Adyen styling in the checkout page. Disable to customize the styling of the checkout page. |
| Integrator Name| The name of the system integrator, in case you are using one.|

## Set up translations

1. In your PrestaShop back office, go to:
2. **Localization** > **Translations** if you are using version 1.6 of PrestaShop.
3. **International** > **Translations** if you are using version 1.7 of PrestaShop
4. Under **Type of translation** select **Installed modules translations**.
5. If you are using version 1.7 of PrestaShop select the Adyen module.
6. Identify the language to be modified and select **Modify**.
7. After modifying a translation select **Save and stay** or **Save**.

`If an original translation contains special syntax, such as %d or %s, the modified translation should also contain the same special syntax.`

