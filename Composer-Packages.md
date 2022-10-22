## Packages Relations Graph

```mermaid
graph TD;
    AlekseonEav-->CustomFormsBuilder;
    CustomFormsBuilder-->WidgetForms;
    CustomFormsEmailNotification-->CustomFormsBuilder;
    CustomFormsFrontend-->CustomFormsBuilder;
    WidgetFormsReCaptcha-->WidgetForms;
```

## AlekseonEav

[AlekseonEav](https://github.com/Alekseon/AlekseonEav)
<p>
This is the core  module of the extension. It creates entities and attributes data structure and allows us to manage scopable attributes.
</p>

## Custom Forms Builder

[magento2-custom-forms-builder](https://github.com/Alekseon/magento2-custom-forms-builder)
<p>
This extension let you create custom forms in Admin panel.
</p>

## Widget Forms

[magento2-widget-forms](https://github.com/Alekseon/magento2-widget-forms)
<p>
Add widgets with Custom forms to forontend views.
</p>

## Custom Forms Email Notification

[magento2-custom-forms-email-notification](https://github.com/Alekseon/magento2-custom-forms-email-notification)
<ul>
<li>Send Email notification email to administrator about new records.</li>
<li>Send Email confirmation email to customer.</li>
</ul>

## Widget Forms ReCaptcha

[magento2-widget-forms-re-captcha](https://github.com/Alekseon/magento2-widget-forms-re-captcha)
<p>
Add Google reCAPTCHA service to protect your widget forms from fraud.
<br>
<a href="https://github.com/Alekseon/magento2-widget-forms/wiki/reCAPTCHA-Validation">Read More</a>
</p>


## Custom Forms Frontend
[magento2-custom-forms-frontend](https://github.com/Alekseon/magento2-custom-forms-frontend)
<p>
For <strong>Custom Forms Builder</strong> in version <strong>102.2.0</strong> and above
</p>