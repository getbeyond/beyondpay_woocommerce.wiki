# Beyond Pay Gateway for WooCommerce
Securely accept credit cards directly on your [WooCommerce](https://woocommerce.com) store using [Beyond](https://getbeyond.com) with this [WordPress](https://wordpress.org/) plugin.

## Configuration

1. From your WordPress **/wp-admin** page, navigate to **WooCommerce > Settings**.
1. Select the **Payments** tab at the top of the screen.
1. Click the **Manage** button for the Beyond Pay Gateway payment method.
1. Proceed to configure payment method options available on this page (see [screenshot](#beyond-pay-for-woocommerce-configuration-settings)):
  - **Enable/Disable** - toggle to control whether this payment method is enabled or disabled
  - **Title** - this controls how this payment method is listed to the consumer during checkout; defaults to "Credit/Debit Card"
  - **Description** - expanded description of this payment method when selected by consumer; defaults to "Pay with your credit or debit card."
  - **Detailed Error Messages** - controls the message returned to the consumer when there is a problem with their payment; defaults to "Something went wrong: %S. Please try again." where **%S** represents the [raw response or error message](https://developer.getbeyond.com/#gateway-result-codes) returned by the gateway
  - **Enable Test Mode** - controls whether transactions are sent to the Test/Sandbox or the Live/Production Beyond Pay Gateway environment and which type of API keys are expected; defaults to Live    
  - **Username, Password, PublicKey, PrivateKey, MerchantCode,** and **MerchantAccountCode** - these are the credentials by which the plugin authenticates to the Beyond Pay Gateway in order to process payments; for Test Mode, you can [request Beyond Pay Gateway sandbox API keys](https://forms.office.com/Pages/ResponsePage.aspx?id=Q9V6UxGq3USJSkGsz2Jk7yRG7q939HJFkFXKp4lfZo1URUJXWFhEMDlDTUs3OVlROEMxOExJQzZGNSQlQCN0PWcu) while live credentials are provided by Beyond once the merchant processing account is approved
  - **Transaction Mode** - controls how authorizations and payment captures are managed
    - Set this to ***Authorization*** to perform only an authorization ("pre-auth") when an order is placed which requires the Order Status to be changed to **Completed** in order for the payment to be captured (usually when an order is shipped)
    - Set this to ***Sale*** to authorize and capture the payment immediately (usually used for digital products)
    - Learn more about best practices for authorization and capture/settlement from the [Visa E-Commerce Risk Management Best Practices document](https://usa.visa.com/dam/VCOM/download/merchants/visa-risk-management-guide-ecommerce.pdf)
  - **Level II/III Data** - controls which extended data elements are automatically sent with transaction requests in order to [optimize interchange rates on B2B cards](https://www.getbeyond.com/b2b-payments/); Level II includes reference number and tax amount, while Level III includes line-item details. Set to Level III to ensure you always qualify for the best rates on eligible corporate purchasing cards. (Tax-exempt transactions are not eligible for Level II interchange rates but may be eligibile for Level III.)
  - **Advanced Styling** - allows for customized styling of the Beyond Pay card collection iframe via CSS
5. Click the **Save Changes** button once you have completed configuration; the page will refresh and a message reading "Your settings have been saved" will display at the top.

You are now ready to accept payments through Beyond Pay Gateway on your WooCommerce store!
