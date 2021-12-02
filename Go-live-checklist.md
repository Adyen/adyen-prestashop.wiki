The setup from your test environment is not copied over to your live environment, so you need to configure live settings for:

* Account
* Finance
* Risk and compliance
* API communication
* Notification webhooks

After you have configured your [live Customer Area](https://ca-live.adyen.com/) and the PrestaShop back office, test your integration by making real payments.

## Account
### Set up your live account structure
* [Create additional merchant accounts](https://docs.adyen.com/account/manage-account-structure#request-merchant-account) if needed for your business.
### Give team members access to the live environment
* [Create a separate user](https://docs.adyen.com/account/users#create) for each team member who needs to access your [live Customer Area](https://ca-live.adyen.com/).
* Give each user the [roles](https://docs.adyen.com/account/user-roles) and account access required to perform their tasks.
* Set up [system messages](https://docs.adyen.com/account/system-messages) to be notified of important events such as chargebacks.
* Consider setting up [two-factor authentication](https://docs.adyen.com/account/two-factor-authentication) for increased security.

### Set up payment methods

The plugin renders the payment methods based on what is enabled in your [Customer Area](https://ca-live.adyen.com/).

* [Add all the payment methods](https://docs.adyen.com/payment-methods#add-payment-methods-to-your-account) that you want to offer to your shoppers.
* If using Google Pay, make sure you've [configured Google Pay in your PrestaShop back office](https://github.com/Adyen/adyen-prestashop/wiki#step-6-set-up-payment-methods).
Check that the payment methods are rendered in the correct order in your checkout. You can change the order of local payment methods in your **[Customer Area](https://ca-live.adyen.com/) > Account > Checkout settings** .
8 Make sure that payments appear correctly on the shopper's bank statement. To make any adjustments to the shopper statement, contact our [Support Team](https://www.adyen.help/hc/en-us/requests/new?ticket_form_id=360000705420).

## Finance

### Receive payouts from Adyen
* [Add information about the bank accounts](https://docs.adyen.com/account/manage-payout-account-details) where you want to receive the payouts from Adyen, if you haven't done so [as part of your application](https://docs.adyen.com/get-started-with-adyen/application-requirements#bank-statement).
* [Review and change how you get paid](https://docs.adyen.com/account/getting-paid#change-how-you-get-paid), if required.
### Use reports for reconciliation
* Set up [automatic generation of reports](https://docs.adyen.com/reporting/downloading-reports).
* Use the [Settlement details report](https://docs.adyen.com/reporting/settlement-detail-report) to reconcile your accounts on a transaction level.
* Consider [automating your reconciliation process](https://docs.adyen.com/reporting/automate-payment-reconciliation).
### (Optional) Set up a Reserve
Consider setting up a [Reserve](https://docs.adyen.com/account/balances#reserve): this is used for refunds and other operational expenses in case of insufficient [in-process funds](https://docs.adyen.com/account/balances#balances-overview).

## Risk and compliance
### Risk webinar
To learn more about risk management with Adyen, sign up for an [upcoming webinar](https://www.adyen.com/education).
By default, your Adyen account has a risk profile based on industry standards.

* Review and [customize](https://docs.adyen.com/risk-management) your risk profile.
* [Set up system messages](https://docs.adyen.com/account/system-messages) about [Fraudulent Payments (NOF)](https://docs.adyen.com/risk-management/understanding-disputes/dispute-process-and-flow#dispute-process) and [Chargebacks (NOC)](https://docs.adyen.com/risk-management/understanding-disputes/dispute-process-and-flow#dispute-process).
 * Make sure that you know how risk rules are triggered, for example by making a payment where the billing address is different from the delivery address, or using different email addresses with the same IP address.
## 3D Secure
Note that for Visa and Mastercard, the enrollment for [3D Secure](https://docs.adyen.com/online-payments/3d-secure) can take up to seven days. This means that you might not be able to offer [3D Secure](https://docs.adyen.com/online-payments/3d-secure) to your shoppers immediately after your [live Customer Area](https://ca-live.adyen.com/) has been activated.

* Configure your own rules for [Dynamic 3D Secure](https://docs.adyen.com/risk-management/dynamic-3d-secure), to have more control over which transactions are processed with [3D Secure](https://docs.adyen.com/online-payments/3d-secure).

### Compliance
When using our PrestaShop plugin, you need to assess your PCI DSS compliance according to the [Self-Assessment Questionnaire A (SAQ A)](https://docs.adyen.com/development-resources/pci-dss-compliance-guide?tab=client_side_encryption_3).

## API communication
* [Generate an API key](https://docs.adyen.com/plugins/prestashop#generate-an-api-key) in your [live Customer Area](https://ca-live.adyen.com/), and [copy it over to the PrestaShop back office](https://docs.adyen.com/plugins/prestashop#set-up-prestashop).
* [Generate a client key](https://docs.adyen.com/plugins/prestashop#generate-a-client-key) in your [live Customer Area](https://ca-live.adyen.com/), and [copy it over to the PrestaShop back office](https://docs.adyen.com/plugins/prestashop#set-up-prestashop).
* Make sure your live API credentials have the following [permissions](https://docs.adyen.com/development-resources/api-credentials#api-permissions):
   * Merchant PAL webservice role
   * Merchant Recurring role
   * API Clientside Encryption Payments role
   * Checkout webservice role
   * Checkout encrypted cardholder data


## Notification webhooks
* [Set up notifications](https://github.com/Adyen/adyen-prestashop/wiki#step-4-set-up-notifications) in your [live Customer Area](https://ca-live.adyen.com/), and in the PrestaShop back office
* Check that you're receiving all [notification types](https://docs.adyen.com/development-resources/webhooks/understand-notifications#event-codes) needed for your integration.
* To [prevent notifications being queued](https://docs.adyen.com/development-resources/webhooks/best-practices#queued-notifications), make sure that you [accept all notifications}(https://docs.adyen.com/development-resources/webhooks#accept-notifications).
* The plugin has a cron job that handles the notifications. To test that this is working correctly:
   1. In your [Customer Area](https://ca-live.adyen.com/), go to **Developers > Webhooks.**
   2. Next to **Standard Notification** , select the edit webhook icon .
   3. Under **Test Notifications** , toggle which notifications you want to test.
   4. Select **Test Configuration** .
   5. If the notification is working correctly, you will see an **Output** : [accepted] and **ResponseCode:** `200`.

## End-to-end testing
To make sure your integration can handle the entire [payment lifecycle](https://docs.adyen.com/account/payments-lifecycle) with real payment details, you need to test possible scenarios with real payment details.

`Payments with real details incur fees. To have enough funds available for refunds, consider setting up a [Reserve](https://docs.adyen.com/plugins/prestashop/go-live-checklist#reserve) .`
For each payment method that you offer, make a successful payment using real details.
Make a payment with resultCode: **Refused** , for example by entering incorrect card details.
Make a payment with refusalReason: **FRAUD** , by triggering multiple risk checks to achieve a risk score above **100** .
Make a [refund](https://docs.adyen.com/plugins/prestashop#refund-an-order) , including a partial refund.
## 3D Secure
* Make a successful payment with 3D Secure authentication.
* Make a 3D Secure payment where the shopper fails to complete the challenge.
* Make sure that [3D Secure](3D Secure) is triggered correctly according to your [Dynamic 3D Secure](https://docs.adyen.com/risk-management/dynamic-3d-secure) settings and your [risk profile](https://docs.adyen.com/risk-management/create-and-use-risk-profiles).

## Next steps
Once you've completed the above checklist, you're ready to accept live payments!
| **Keep your plugin up to date **  | **Manage your live account** |
| ------------- | ------------- |
| [Subscribe to our releases on GitHub](https://github.com/Adyen/adyen-prestashop/releases) | [Learn how to manage your Adyen account after your integration is live.](https://docs.adyen.com/account)  |