>[!CAUTION]
> At the moment only the `create_order` webhook is supported

Webhooks are notifications that are triggered at certain events to a pre-configured URL. Events triggered in WooCommerce can directly notify your ERP to perform close-to-real-time syncing

- Supported Webhooks URLs are visible in the WooCommerce Setup form. 
- You can click on **Generate Secret** to generate a webhook secret that you must set in your WooCommerce webshop configuration.

- <img width="800" alt="Screenshot 2024-11-12 at 7 11 26 PM" src="https://github.com/user-attachments/assets/4446522e-8716-4f7b-b549-e21744270acf">

Now that webhooks are setup in your ERP, [here is a resource on how to setup webhooks in WooCommerce](https://woocommerce.com/document/webhooks/)

> [!NOTE]
> The use of webhooks or periodical syncing should be a decision based on the volume of WooCommerce orders and your business use case.