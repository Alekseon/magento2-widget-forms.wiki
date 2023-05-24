## Goals

## 1. Create Survey Form

To create form go to Content -> Elements -> Manage Custom Forms, and <strong>Add New Form</strong>.

<ul>
<li><strong>Title</strong> - set form title</li>
<li><strong>Can use as frontend widget</strong> - set to <strong>yes</strong>, to use it later as widget on frontend.</li>
<li><strong>Group Fields In</strong> - set to <strong>Tabs</strong>, to group survey fields in separated tabs in admin view. (optional)</li>
</ul>

<table><tr><td>
<img src="https://i.imgur.com/iGEMPze.png"/>
</td></tr></table>

## 2. Add Survey Fields

In <strong>Form Fields</strong> tab, create 3 tabs (steps), for example <strong>Personal Info</strong>, <strong>Question</strong>, <strong>Summary</strong>
<table><tr><td>
<img src="https://i.imgur.com/mbkj9kV.png"/>
</td></tr></table>

Add fields in <strong>Personal Info</strong> tab:
<ul>
<li><strong>Name</strong> - set it as <strong>Text Field</strong> and <strong>required</strong></li>
<li><strong>Email</strong> - set it as <strong>Text Field</strong> and <strong>required</strong></li>
</ul>

<table><tr><td>
<img src="https://i.imgur.com/iEK9Xnd.png"/>
</td></tr></table>

Add fields in <strong>Questions</strong> tab:
<ul>
<li><strong>How do You rate our products?</strong> - set it as <strong>Rating</strong> and <strong>required</strong></li> (we will set options in next step)
<li><strong>How Did You find our website?</strong> - set it as <strong>Dropdown</strong> and <strong>required</strong></li> (we will set options in next step)
<li><strong>Is this first time You have visited the website?</strong> - set it as <strong>Dropdown</strong> and <strong>required</strong></li>
</ul>

<table><tr><td>
<img src="https://i.imgur.com/yjNrHP4.png"/>
</td></tr></table>

Add fields in <strong>Summary</strong> tab:
<ul>
<li><strong>Any additional comments</strong> - set it as <strong>Text Area</strong></li>
<li><strong>Agree to Terms and Conditions</strong> - set it as <strong>Yes/No</strong> and <strong>required</strong></li></li>
</ul>

<table><tr><td>
<img src="https://i.imgur.com/0V21H5M.png"/>
</td></tr></table>

Read more about form input types <a target="_blank" href="https://github.com/Alekseon/magento2-widget-forms/wiki/Form-Input-Types">here</a>.

## 3. Add options to Dropdown Fields

Lets add options to <strong>Dropdown</strong> fields. Options can be added only to seved fields, click <strong>Save and Continue</strong> button form before.
<br>
We have 2 fields with dropdown options:

### How do You rate our products?

For this field we want define custom options. Go to field <strong>Advanced Settings</strong>, there You can define options in <strong>Manage Options </strong> section.

<table><tr><td>
<img src="https://i.imgur.com/diBNJP6.png" />
</td></tr></table>

### Is this first time You have visited the website?

For this field we want to have options <strong>Yes</strong> and <strong>No</strong>.
You can simply select <strong>Yes/No</strong> as <strong>Option Source</strong> on this field.

<table><tr><td>
<img src="https://i.imgur.com/rbbgO7o.png" />
</td></tr></table>

## 4. Enable Multisteps

## 5. Setup Confirmation Email

## 6. Enable Re-captcha

## 7. Place Survey on CMS Page

## 8. Result