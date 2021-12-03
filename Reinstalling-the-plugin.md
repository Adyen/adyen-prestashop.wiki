When you reinstall the plugin, the plugin takes care of most of its configurations and functions except for the items listed below. We recommend that you follow the steps here to make sure that when you reinstall the plugin, it won't pick up settings from a previous installation.

* Order statuses

The plugin keeps the **Waiting for payment** and **Payment needs attention** order statuses because existing orders might still use them. If you would also like to remove these statuses, first make sure that these are no longer in use.

To check if these statuses are still in use:

1. Go to the **Orders** page in your PrestaShop admin panel.
2. Filter the orders for the **Waiting for payment** and **Payment needs attention** order statuses.
3. If there are any, move them to another status that you would like to use.

When there are no more orders using these statuses, you can delete these statuses from your order status list.

* Configurations

The plugin keeps the A**DYEN_OS_WAITING_FOR_PAYMENT** and **ADYEN_OS_PAYMENT_NEEDS_ATTENTION** configuration fields in your database in case there are still orders in your system with the corresponding statuses. If you have already removed the statuses, you can also remove these leftover configurations.