## Packages Dependency relationships Graph

```mermaid
graph TD;
    AlekseonEav:::baseModule-->CustomFormsBuilder:::baseModule;
    CustomFormsBuilder-->CustomFormsFrontend:::baseModule;
    CustomFormsEmailNotification:::addonModule-->CustomFormsBuilder;
    CustomFormsFrontend:::baseModule-->WidgetForms;
    CustomFormsStatistics:::addonModule-->CustomFormsBuilder;
    WidgetFormsReCaptcha:::addonModule-->WidgetForms:::baseModule;
    WidgetFormsCloudflareTurnstile-->WidgetFormsReCaptcha:::baseModule;
    HyväCompatModule-->WidgetForms;
    classDef baseModule fill:#9f6;
    classDef addonModule fill:#69f;
```

## AlekseonEav
<p>
    <img src="https://poser.pugx.org/alekseon/alekseon-eav/v/stable"
         alt="Latest Stable Version">
    <img src="https://poser.pugx.org/alekseon/alekseon-eav/downloads"
         alt="Total Downloads">
  <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/Alekseon/AlekseonEav?style=flat">
     <img alt="GitHub forks" src="https://img.shields.io/github/forks/alekseon/AlekseonEav?style=flat">
<br>
   <a href="https://GitHub.com/Alekseon/AlekseonEav/issues/"> 
    <img src="https://img.shields.io/github/issues/Alekseon/AlekseonEav.svg" alt="">
   </a>
   <a href="https://GitHub.com/Alekseon/AlekseonEav/pull"> 
    <img src="https://img.shields.io/github/issues-pr/Alekseon/AlekseonEav.svg" alt="">
   </a>   
<br>
   <a href="https://github.com/Alekseon/AlekseonEav/actions/workflows/coding-standard.yml"> 
    <img src="https://github.com/Alekseon/AlekseonEav/actions/workflows/coding-standard.yml/badge.svg?branch=master" alt="">
   </a>
   <a href="https://github.com/Alekseon/AlekseonEav/actions/workflows/integration.yml"> 
    <img src="https://github.com/Alekseon/AlekseonEav/actions/workflows/integration.yml/badge.svg?branch=master" alt="">
   </a>
  <br>
  <a href="https://github.com/Alekseon/AlekseonEav">https://github.com/Alekseon/AlekseonEav</a>
</p>
<p>
This is the core  module of the extension. It creates entities and attributes data structure and allows us to manage scopable attributes.
</p>

## Custom Forms Builder
<p>
  <img src="https://poser.pugx.org/alekseon/custom-forms-builder/v/stable"
         alt="Latest Stable Version">
  <img src="https://poser.pugx.org/alekseon/custom-forms-builder/downloads"
         alt="Total Downloads">
  <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/Alekseon/magento2-custom-forms-builder?style=flat">
     <img alt="GitHub forks" src="https://img.shields.io/github/forks/alekseon/magento2-custom-forms-builder?style=flat">
  <br>
   <a href="https://GitHub.com/Alekseon/magento2-custom-forms-builder/issues/"> 
    <img src="https://img.shields.io/github/issues/Alekseon/magento2-custom-forms-builder.svg" alt="">
   </a>
   <a href="https://GitHub.com/Alekseon/magento2-custom-forms-builder/pull"> 
    <img src="https://img.shields.io/github/issues-pr/Alekseon/magento2-custom-forms-builder.svg" alt="">
   </a>
  <br>
   <a href="https://github.com/Alekseon/magento2-custom-forms-builder/actions/workflows/coding-standard.yml"> 
    <img src="https://github.com/Alekseon/magento2-custom-forms-builder/actions/workflows/coding-standard.yml/badge.svg?branch=master" alt="">
   </a>
   <a href="https://github.com/Alekseon/magento2-custom-forms-builder/actions/workflows/integration.yml"> 
    <img src="https://github.com/Alekseon/magento2-custom-forms-builder/actions/workflows/integration.yml/badge.svg?branch=master" alt="">
    </a>
    <br>
  <a href="https://github.com/Alekseon/magento2-custom-forms-builder">https://github.com/Alekseon/magento2-custom-forms-builder</a>
</p>
<p>
This extension let you create custom forms in Admin panel.
</p>

## Custom Forms Frontend
<p>
   <img src="https://poser.pugx.org/alekseon/custom-forms-frontend/v/stable"
         alt="Latest Stable Version">
   <img src="https://poser.pugx.org/alekseon/custom-forms-frontend/downloads"
         alt="Total Downloads">
   <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/Alekseon/magento2-custom-forms-frontend?style=flat">
     <img alt="GitHub forks" src="https://img.shields.io/github/forks/alekseon/magento2-custom-forms-frontend?style=flat">
   <br>
   <a href="https://GitHub.com/Alekseon/magento2-custom-forms-frontend/issues/"> 
    <img src="https://img.shields.io/github/issues/Alekseon/magento2-custom-forms-frontend.svg" alt="">
   </a>
   <a href="https://GitHub.com/Alekseon/magento2-custom-forms-frontend/pull"> 
    <img src="https://img.shields.io/github/issues-pr/Alekseon/magento2-custom-forms-frontend.svg" alt="">
   </a>
  <br>
   <a href="https://github.com/Alekseon/magento2-custom-forms-frontend/actions/workflows/coding-standard.yml"> 
    <img src="https://github.com/Alekseon/magento2-custom-forms-frontend/actions/workflows/coding-standard.yml/badge.svg?branch=main" alt="">
   </a>
   <a href="https://github.com/Alekseon/magento2-custom-forms-frontend/actions/workflows/integration.yml"> 
    <img src="https://github.com/Alekseon/magento2-custom-forms-frontend/actions/workflows/integration.yml/badge.svg?branch=main" alt="">
    </a>
    <br>
  <a href="https://github.com/Alekseon/magento2-custom-forms-frontend">https://github.com/Alekseon/magento2-custom-forms-frontend</a>
</p>
<p>
This module is responsible for presenting custom forms data on frontend.
<br>
For <strong>Custom Forms Builder</strong> in version <strong>102.2.0</strong> and above
</p>

## Widget Forms
<p>
    <img src="https://poser.pugx.org/alekseon/widget-forms/v/stable"
         alt="Latest Stable Version">
    <img src="https://poser.pugx.org/alekseon/widget-forms/downloads"
         alt="Total Downloads">
     <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/Alekseon/magento2-widget-forms?style=flat">
     <img alt="GitHub forks" src="https://img.shields.io/github/forks/alekseon/magento2-widget-forms?style=flat">
   <br>
   <a href="https://GitHub.com/Alekseon/magento2-widget-forms/issues/"> 
    <img src="https://img.shields.io/github/issues/Alekseon/magento2-widget-forms.svg" alt="">
   </a>
   <a href="https://GitHub.com/Alekseon/magento2-widget-forms/pull"> 
    <img src="https://img.shields.io/github/issues-pr/Alekseon/magento2-widget-forms.svg" alt="">
   </a>
   <br>
   <a href="https://github.com/Alekseon/magento2-widget-forms/actions/workflows/coding-standard.yml"> 
    <img src="https://github.com/Alekseon/magento2-widget-forms/actions/workflows/coding-standard.yml/badge.svg?branch=master" alt="">
   </a>
   <a href="https://github.com/Alekseon/magento2-widget-forms/actions/workflows/integration.yml"> 
    <img src="https://github.com/Alekseon/magento2-widget-forms/actions/workflows/integration.yml/badge.svg?branch=master" alt="">
   </a>
  <br>
  <a href="https://github.com/Alekseon/magento2-widget-forms">https://github.com/Alekseon/magento2-widget-forms</a>
</p>
<p>
Add widgets with Custom forms to forontend views.
</p>

## Custom Forms Email Notification
<p>
    <img src="https://poser.pugx.org/alekseon/custom-forms-email-notification/v/stable"
         alt="Latest Stable Version">
    <img src="https://poser.pugx.org/alekseon/custom-forms-email-notification/downloads"
         alt="Total Downloads">
     <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/Alekseon/magento2-custom-forms-email-notification?style=flat">
     <img alt="GitHub forks" src="https://img.shields.io/github/forks/alekseon/magento2-custom-forms-email-notification?style=flat">
   <br>
   <a href="https://GitHub.com/Alekseon/magento2-custom-forms-email-notification/issues/"> 
    <img src="https://img.shields.io/github/issues/Alekseon/magento2-custom-forms-email-notification.svg" alt="">
   </a>
   <a href="https://GitHub.com/Alekseon/magento2-custom-forms-email-notification/pull"> 
    <img src="https://img.shields.io/github/issues-pr/Alekseon/magento2-custom-forms-email-notification.svg" alt="">
   </a>
  <br>
   <a href="https://github.com/Alekseon/magento2-custom-forms-email-notification/actions/workflows/coding-standard.yml"> 
    <img src="https://github.com/Alekseon/magento2-custom-forms-email-notification/actions/workflows/coding-standard.yml/badge.svg?branch=main" alt="">
   </a>
   <a href="https://github.com/Alekseon/magento2-custom-forms-email-notification/actions/workflows/integration.yml"> 
    <img src="https://github.com/Alekseon/magento2-custom-forms-email-notification/actions/workflows/integration.yml/badge.svg?branch=main" alt="">
    </a>
   <br>
  <a href="https://github.com/Alekseon/magento2-custom-forms-email-notification">https://github.com/Alekseon/magento2-custom-forms-email-notification</a>
</p>
<ul>
<li>Send Email notification email to administrator about new records.</li>
<li>Send Email confirmation email to customer.</li>
</ul>

## Widget Forms ReCaptcha
<p>
    <img src="https://poser.pugx.org/alekseon/widget-forms-re-captcha/v/stable"
         alt="Latest Stable Version">
    <img src="https://poser.pugx.org/alekseon/widget-forms-re-captcha/downloads"
         alt="Total Downloads">
     <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/Alekseon/magento2-widget-forms-re-captcha?style=flat">
     <img alt="GitHub forks" src="https://img.shields.io/github/forks/alekseon/magento2-widget-forms-re-captcha?style=flat">
   <br>
   <a href="https://GitHub.com/Alekseon/magento2-widget-forms-re-captcha/issues/"> 
    <img src="https://img.shields.io/github/issues/Alekseon/magento2-widget-forms-re-captcha.svg" alt="">
   </a>
   <a href="https://GitHub.com/Alekseon/magento2-widget-forms-re-captcha/pull"> 
    <img src="https://img.shields.io/github/issues-pr/Alekseon/magento2-widget-forms-re-captcha.svg" alt="">
   </a>
  <br>
   <a href="https://github.com/Alekseon/magento2-widget-forms-re-captcha/actions/workflows/coding-standard.yml"> 
    <img src="https://github.com/Alekseon/magento2-widget-forms-re-captcha/actions/workflows/coding-standard.yml/badge.svg?branch=main" alt="">
   </a>
   <a href="https://github.com/Alekseon/magento2-widget-forms-re-captcha/actions/workflows/integration.yml"> 
    <img src="https://github.com/Alekseon/magento2-widget-forms-re-captcha/actions/workflows/integration.yml/badge.svg?branch=main" alt="">
   </a>
   <br>
  <a href="https://github.com/Alekseon/magento2-widget-forms-re-captcha">https://github.com/Alekseon/magento2-widget-forms-re-captcha</a>
</p>
<p>
Add Google reCAPTCHA service to protect your widget forms from fraud.
<br>
<a href="https://github.com/Alekseon/magento2-widget-forms/wiki/reCAPTCHA-Validation">Read More</a>
</p>

## Custom Forms Statistics
<p>
    <img src="https://poser.pugx.org/alekseon/widget-forms-statistics/v/stable"
         alt="Latest Stable Version">
    <img src="https://poser.pugx.org/alekseon/widget-forms-statistics/downloads"
         alt="Total Downloads">
     <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/Alekseon/magento2-custom-forms-statistics?style=flat">
     <img alt="GitHub forks" src="https://img.shields.io/github/forks/alekseon/magento2-custom-forms-statistics?style=flat">
   <br>
   <a href="https://GitHub.com/Alekseon/magento2-custom-forms-statistics/issues/"> 
    <img src="https://img.shields.io/github/issues/Alekseon/magento2-custom-forms-statistics.svg" alt="">
   </a>
   <a href="https://GitHub.com/Alekseon/magento2-custom-forms-statistics/pull"> 
    <img src="https://img.shields.io/github/issues-pr/Alekseon/magento2-custom-forms-statistics.svg" alt="">
   </a>
   <br>
   <a href="https://github.com/Alekseon/magento2-custom-forms-statistics/actions/workflows/coding-standard.yml"> 
    <img src="https://github.com/Alekseon/magento2-custom-forms-statistics/actions/workflows/coding-standard.yml/badge.svg?branch=master" alt="">
   </a>
   <a href="https://github.com/Alekseon/magento2-custom-forms-statistics/actions/workflows/integration.yml"> 
    <img src="https://github.com/Alekseon/magento2-custom-forms-statistics/actions/workflows/integration.yml/badge.svg?branch=master" alt="">
   </a>
  <br>
  <a href="https://github.com/Alekseon/magento2-custom-forms-statistics">https://github.com/Alekseon/magento2-custom-forms-statistics</a>
</p>
<p>
View with statistics for custom forms.
<br>
For <strong>Custom Forms Builder</strong> in version <strong>102.3.0</strong> and above
</p>

## [OPTIONAL] Hyvä Compat Module
<p>
  <a href="https://gitlab.hyva.io/hyva-themes/hyva-compat/magento2-alekseon-widget-forms">https://gitlab.hyva.io/hyva-themes/hyva-compat/magento2-alekseon-widget-forms</a>
</p>
<p>
Optional extention for Hyvä Compatibility
</p>

## [OPTIONAL] Widget Forms Cloudflare Turnstile
<p>
    <img src="https://poser.pugx.org/alekseon/magento2-widget-forms-cloudflare-turnstile/v/stable"
         alt="Latest Stable Version">
    <img src="https://poser.pugx.org/alekseon/magento2-widget-forms-cloudflare-turnstile/downloads"
         alt="Total Downloads">
     <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/Alekseon/magento2-widget-forms-cloudflare-turnstile?style=flat">
     <img alt="GitHub forks" src="https://img.shields.io/github/forks/alekseon/magento2-widget-forms-cloudflare-turnstile?style=flat">
   <br>
   <a href="https://GitHub.com/Alekseon/magento2-widget-forms-cloudflare-turnstile/issues/"> 
    <img src="https://img.shields.io/github/issues/Alekseon/magento2-widget-forms-cloudflare-turnstile.svg" alt="">
   </a>
   <a href="https://GitHub.com/Alekseon/magento2-widget-forms-cloudflare-turnstile/pull"> 
    <img src="https://img.shields.io/github/issues-pr/Alekseon/magento2-widget-forms-cloudflare-turnstile.svg" alt="">
   </a>
  <br>
   <a href="https://github.com/Alekseon/magento2-widget-forms-cloudflare-turnstile/actions/workflows/coding-standard.yml"> 
    <img src="https://github.com/Alekseon/magento2-widget-forms-cloudflare-turnstile/actions/workflows/coding-standard.yml/badge.svg?branch=main" alt="">
   </a>
   <a href="https://github.com/Alekseon/magento2-widget-forms-cloudflare-turnstile/actions/workflows/integration.yml"> 
    <img src="https://github.com/Alekseon/magento2-widget-forms-cloudflare-turnstile/actions/workflows/integration.yml/badge.svg?branch=main" alt="">
   </a>
   <br>
  <a href="https://github.com/Alekseon/magento2-widget-forms-cloudflare-turnstile">https://github.com/Alekseon/magento2-widget-forms-cloudflare-turnstile</a>
</p>
<p>
Cloudflare Turnstile form validation
<br>
<a href="https://github.com/Alekseon/magento2-widget-forms/wiki/reCAPTCHA-Validation">Read More</a>
</p>