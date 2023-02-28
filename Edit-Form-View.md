## General

### Form Properties
<table><tr><td>
<img src="https://i.imgur.com/tH8Np60.png"/>
</td></tr></table>
<ul>
<li><strong>Title</strong> - form title</li>
<li><strong>Show in adminhtml menu</strong> - if Yes then Form is available from admin menu -> Marketing -> Custom Forms</li>
<li><strong>Can use as frontend widget</strong> - if Yes then form is allowed to be used as widget on frontend</li>
<li><strong>Form Identifier</strong> - for develper usage: <a href="https://github.com/Alekseon/magento2-widget-forms/wiki/Display-Widget-Form-Programmatically">Display Widget Form Programmatically</a></li>
<li><strong>Group Fields In</strong> - select if fields are grouped in fieldsets or separated tabs on form record edit page in admin</li>
</ul>

### Admin Note
<table><tr><td>
<img src="https://i.imgur.com/BF0rThj.png"/>
</td></tr></table>
For internal use. You can keep here any important information about form, for example what is its purpose or where it is used on frontend.

## Form Fields

<table><tr><td>
<img src="https://i.imgur.com/jWGHQXZ.png"/>
</td></tr></table>

Here You can manage form fields.
<ul>
<li><strong>Field Label</strong> - Name of input field</li>
<li><strong>Frontend Input</strong> - Slelect one of <a href="https://github.com/Alekseon/magento2-widget-forms/wiki/Form-Input-Types">Input Types</a></li>
<li><strong>Is Required</strong> - set if input value is required</li>
<li><strong>Sort Order</strong> -  sort fields by this value ascending</li>
</ul>


## Confirmation Email
### Admin Confirmation Email
<a href="https://github.com/Alekseon/magento2-widget-forms/wiki/New-Entity-Notification-Email">Notify admin By Email about new entities</a>

### Customer Confirmation Email
<a href="https://github.com/Alekseon/magento2-widget-forms/wiki/Confirmation-Email">Customer Confirmation Email</a>

## Widget Settings
<span>This tab is visible only when <strong>Can use as frontend widget</strong> is <strong>Yes</strong></span>
<ul>
<li><strong>Frontend Form Description</strong> - description which can be displayed on frontend widget</li>
<li><strong>Submit Button Label</strong> - replace default label <strong>Submit</strong> by Your own</li>
<li><strong>Form Submit Success Title</strong> - replace default title <strong>Success</strong> by Your own</li>
<li><strong>Form Submit Success Message</strong> - replace default message <strong>Thank You!</strong> by Your own</li>
<li><strong>Enable Multiple Steps</strong></li>
<li><strong>ReCaptcha Type</strong> - set reCapthca type. Read more: <a href="https://github.com/Alekseon/magento2-widget-forms/wiki/reCAPTCHA-Validation">reCAPTCHA Validation</a></li>
</ul>

## Newsletter Settings 
<span>This tab is visible only when <strong>Can use as frontend widget</strong> is <strong>Yes</strong></span>
<a href="https://github.com/Alekseon/magento2-widget-forms/wiki/Newsletter-Subscription">Newsletter Subscription</a>