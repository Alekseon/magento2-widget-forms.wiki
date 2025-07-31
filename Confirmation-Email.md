Email Confirmation functionality is added by package: [magento2-custom-forms-email-notification](https://github.com/Alekseon/magento2-custom-forms-email-notification)

For each form You can set confirmation email send to customer after submition in
<strong>Confirmation email</strong> tab on form edit page. 
<br>This configuration is available only if <strong>Can use as frontend widget</strong> is set to <strong>yes</strong>.
<ul>
<li><strong>Send confirmation Email to customer</strong> -  email will be send only if this is <strong>yes</strong></li>
<li><strong>Email field</strong> - select field contaning customer email, all form <strong>Text Fields</strong> are on this list.</li>
<li><strong>Sender</strong></li>
<li><strong>Template</strong> - email template, you can find below more informations about creating custom templates.</li>
<li><strong>Copy To</strong> - comma-separated emails list.</li>
</ul>

<table><tr><td>
<img src="https://i.imgur.com/hTQg2t6.png"/>
</td></tr></table>

## Email Template

By default email template contains message:

````
Thank you for getting in touch!.
````

Its easy to create own email template under:
<br/>
<strong>Marketing</strong> -> Communications -> <strong>Email Templates</strong>

You can find more informations about Mageto Email Templates here: <a href="https://developer.adobe.com/commerce/frontend-core/guide/templates/email/">https://developer.adobe.com/commerce/frontend-core/guide/templates/email/</a>

After You have created custom template, you can us <a href="https://github.com/Alekseon/magento2-widget-forms/wiki/Template-Variables">Template Variables</a> to use form values in email content.

## Notice

Email sending is disabled when the Magento_CustomerSampleData module is installed. Read more [here](https://github.com/Alekseon/magento2-widget-forms/wiki/Emails-Not-Sent-with-Magento_CustomerSampleData).
