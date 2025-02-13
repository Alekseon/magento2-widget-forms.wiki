reCAPTCHA is a free service that protects your site from spam and abuse. It uses advanced risk analysis techniques to tell humans and bots apart.

Captcha Validation is added by package: 
[magento2-widget-forms-re-captcha](https://github.com/Alekseon/magento2-widget-forms-re-captcha)

WidgetForms use native Magento ReCaptcha solution.
[https://docs.magento.com/user-guide/stores/security-google-recaptcha.html](https://docs.magento.com/user-guide/stores/security-google-recaptcha.html)

WidgetForms supports below captcha types:
 - Magento Captcha<sup>1</sup>
 - reCAPTCHA v2 ("I am not a robot")
 - reCAPTCHA v2 Invisible
 - reCAPTCHA v3 Invisible
 - Cloudflare Turnstile (Require <a href="https://github.com/Alekseon/magento2-widget-forms-cloudflare-turnstile">Alekseon_WidgetFormsCloudflareTurnstile</a> module)

<sup>1</sup> Added in alekseon/widget-forms-re-captcha version 100.1.0

## Enable recaptcha

1. Configure ReCaptcha
<ul>
<li><strong>Google reCAPTCHA</strong> service in magento configuration under:
<br>
Stores -> Configuration -> Security -> Google reCAPTCHA Storefront</li>
<li><strong>Magento Captcha</strong> in magento configuration under:
<br>
Stores -> Configuration -> Customers -> Customer Configuration -> CAPTCHA</li>
</ul>

2. Select ReCaptcha type on Form edit page in field "ReCaptcha Type" in "Widget Settings" tab.

## Cloudflare Turnstile
This module integrates Magento Cloudflare Turnstile (<a href="https://github.com/Pixel-Open/magento-cloudflare-turnstile">https://github.com/Pixel-Open/magento-cloudflare-turnstile</a>) module with <a href="https://github.com/Alekseon/magento2-widget-forms">Widget Forms</a>.

You may install this package via composer:  
  
```  
composer require alekseon/widget-forms-cloudflare-turnstile
bin/magento setup:upgrade  
```  

This module requires [magento2-widget-forms-re-captcha](https://github.com/Alekseon/magento2-widget-forms-re-captcha) version 100.2.3 or higher.

