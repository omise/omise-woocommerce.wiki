> The document has been written using Omise-WooCommerce v2.0.0 as a plugin for demonstration.

**S**etup and enable Omise WooCommerce plugin to start accepting payments through Omise payment gateway. This document will walk you through the steps in setting up Omise-WooCommerce and how to enable the plugin.

![screencapture-127-0-0-1-wp-admin-admin-php-1500054720886](https://user-images.githubusercontent.com/2154669/28224062-ee44cf0e-68f7-11e7-989c-b45c63ae098b.png)

In this document we will focus on setting up Omise credentials (public / secret keys) into your WooCommerce store and enable Omise payment to display at your checkout page.

1. Enter to your WordPress admin page, then click `Omise` link at the sidebar menu.
2. You will see the same screen as the screenshot above, at the **Payment Settings** section, here is the place you will set Omise `public key` and `secret key` (for test, or live) to connect your store with Omise service.
3. Check at `Test mode` checkbox if you want to perform a test transaction.

![001](https://user-images.githubusercontent.com/2154669/28223370-54503f02-68f5-11e7-8ef1-5dd2a203a89a.jpg)

4. Back to top of the page, check `Enable/Disable` checkbox to enable the payment method. This setting allows Omise Credit / Debit Card solution to be displayed on your checkout page.

![003](https://user-images.githubusercontent.com/2154669/28224152-3da7cd6c-68f8-11e7-9911-83832cfe62ab.jpg)

5. Now if you head to your checkout page, you will see a new payment method appears next to your billing form.

<img width="1552" alt="screen shot 2560-07-15 at 12 58 07 am" src="https://user-images.githubusercontent.com/2154669/28224299-c85b5348-68f8-11e7-8775-86f3e2e07703.png">

> ℹ️ **Note**  
> Public key and secret key for test account can be found at https://dashboard.omise.co/test/keys  
> and https://dashboard.omise.co/live/keys for live account.