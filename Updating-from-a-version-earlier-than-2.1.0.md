
If you are already using an Adyen PrestaShop plugin version earlier than 2.1.0 and want to use the latest version, proceed as follows:

1. Uninstall the existing Adyen plugin.
* In the **Configure** drop-down menu select **Uninstall** if you are using version 1.6 of PrestaShop.
* In the **Upgrade** drop-down menu select **Uninstall** if you are using version 1.7 of PrestaShop.
2. Manually remove the **/adyen** folder from the **/modules** folder.
This is necessary because the plugin name has changed from `adyen` to `adyenofficial`.
3. Install the latest plugin version as described in [Step 1: Install the plugin](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#step-1-install-the-plugin).
4. Configure the latest plugin version as described in [Step 4: Set up the plugin in PrestaShop back office](https://github.com/Adyen/adyen-prestashop/wiki/Installation-and-Setup#step-4-set-up-notifications).

