> ⚠️ **These docs are for version 2 of the Mollie extension for Magento® 2.**
> Are you using version 3? Then we recommend reading [Second Chance Email](https://github.com/mollie/magento2/blob/master/docs/en/SECOND_CHANCE_EMAIL.md) instead.


***
Send an e-mail to customers with a failed or unfinished payment to give them a second chance on finishing the payment through the PaymentLink and revive their order. You can either send these payment reminders manually or activate the e-mail fully automated.
# Second Chance Email
![secondchance](https://user-images.githubusercontent.com/24823946/99963378-fd69a880-2d91-11eb-9f19-1bf2e6e89baa.jpg)





# Configure The Second Chance Email
![Schermafbeelding 2021-06-23 om 11 36 41](https://user-images.githubusercontent.com/24823946/123074120-51ffff80-d417-11eb-9da8-0d87d2b9e2dd.png)

**Enable Second Chance Email**

This will add a "send second chance email" button to the orders in the back-end. This email is only sent after triggering this manually.

**Second Chance Email Template**

Email template is chosen based on theme fallback when "Default" option is selected. You can edit this e-mail using the Email Template Manager in Magento and assign your personalized Template.

	
**Automatically Send Second Chance Emails**

This will schedule the "second chance email" fully automatically based on the delay configured below. The sent and queued emails can be found in the Sales > Mollie Payment Reminders tab. Only orders with the status "pending" without a valid transaction on the same email address of the client will be added to the queue.

**Second Chance Email Delay**

Configure the delay in hours when the "second chance email" should be sent.



# Manually Sent through Back-end 
With this feature, you make it possible to send an e-mail to customers with a failed or unfinished payment to give them a second chance on finishing the payment through the PaymentLink and revive their order.

If you enable the 'send second chance email' option, a button will appear on your orders in the back-end.
This email is only sent after triggering this manually.

<img width="1649" alt="Schermafbeelding 2020-04-03 om 08 57 48" src="https://user-images.githubusercontent.com/24823946/78333175-a22c4100-7589-11ea-953b-348e1f66403c.png">



# Edit The Second Chance Email

Email template is chosen based on theme fallback when "Default" option is selected. 

You can edit this e-mail using the Email Template Manager in Magento and assign your personalized Template.

You can find the Email Template manager in **Marketing** > **Email Templates**
To load the Mollie Second Chance Email; Go to the **Email Templates** page and click **Add New Template**. 

Select **Mollie Second Chance**.



<img width="1802" alt="Schermafbeelding 2020-04-03 om 09 18 04" src="https://user-images.githubusercontent.com/24823946/78334429-0f40d600-758c-11ea-9b85-7e90ceb649cd.png">

From here you can edit the email template however it fits your needs and the tone of voice of your shop.

After saving the template you can assign the edited template to the desired store-view.
