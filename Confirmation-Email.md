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

Form Emails can output <strong>Form title</strong>, <strong>Field label</strong>, <strong>Field value</strong>.
(Package <a href="https://github.com/Alekseon/magento2-custom-forms-frontend">magento2-custom-forms-frontend</a> is required)
<br>
If you want to add those values to form email template, you can use the following variables:

````
{{formTitle}}
{{fieldLabel id="field_identifier"}}
{{fieldValue id="field_identifier"}}
````
<strong>field_identifier</strong> - Each form field has his unique identifier:
<table><tr><td>
<img src="https://i.imgur.com/bR1sZeQ.png"/>
</td></tr></table>

Use this identifer in template:
````
{{fieldValue id="1666602651_1"}}
````

<strong>Notice</strong>: Field identifier is editable, You can always change it to more significant code.

<strong>Notice</strong>: You can use fieldValue directive for listed below field types:
<ul>
<li>Text Field</li>
<li>Text Area</li>
<li>Yes/No</li>
<li>Dropdown</li>
<li>Multi Select</li>
<li>Image</li>
</ul>

After You have created custom template, you can select it as <strong>Template</strong> in <strong>Customer Confirmation Email</strong>

### Example
If we have <strong>Name</strong> field with identifier <strong>name</strong> in form:
<table><tr><td>
<img src="https://i.imgur.com/cg6sGnM.png"/>
</td></tr></table>
Then we can create template with content like this:

````
Thank You {{fieldValue id="name"}}.
We have received your request for {{formTitle}}.
````