You can be notify by email about new entities in any of forms.

Notification Email functionality is added by package: [magento2-custom-forms-email-notification](https://github.com/Alekseon/magento2-custom-forms-email-notification)

## Configuration

<strong>Stores</strong> -> <strong>Configuration</strong> -> ALEKSEON EXTENSIONS -> <strong>Custom Forms</strong>

<ul>
<li>Email Sender</li>
<li>Email Template</li>
<li><strong>Send Email To</strong> - list of receiver email addresses comma separated.</li>
</ul>

<table><tr><td>
<img src="https://i.imgur.com/10Z3dDk.png"/>
</td></tr></table>

## Form settings

You can enable administrator notifications about new entities on each form separately in field <strong>Notify admin By Email about new entities</strong> in <strong>Confirmation Email</strong> tab.

<table><tr><td>
<img src="https://i.imgur.com/UNjeakc.png"/>
</td></tr></table>

If You select which attriute contains customer email then <strong>Reply-To</strong> header is filled in email. 
<table><tr><td>
<img src="https://i.imgur.com/ecxxvBh.png"/>
</td></tr></table>

## Notice

Email sending is disabled when the Magento_CustomerSampleData module is installed. Read more [here](https://github.com/Alekseon/magento2-widget-forms/wiki/Emails-Not-Sent-with-Magento_CustomerSampleData).