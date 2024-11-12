One-way Sales Order syncing, from WooCommerce to ERPNext, is supported.

Once order syncing is enabled, set these fields to setup automatic order syncing:
- **Orders Per Page**: Determines how many orders must be fetched in a single Sales Orders retrieval request to WooCommerce
- **Order Sync Frequency:** Determines how often Sales Orders should be pulled in from WooCommerce. This depends upon the velocity of your business transactions.
- **Filters - Order Status:** You can also decide what kind of Sales Orders **should be synced** to ERPNext based on their status. The accepted options are `pending`, `processing`, `on-hold`, `completed`, `cancelled`, `refunded`, `failed` and `trash`. 

- <img width="800" alt="Screenshot 2024-11-12 at 6 54 37 PM" src="https://github.com/user-attachments/assets/b39ab79a-5311-4abb-b774-1e3559d7f9dd">

>[!NOTE]
> You can also manually sync orders by clicking on **Sync > Orders from WooCommerce** in the toolbar of the WooCommerce Setup form