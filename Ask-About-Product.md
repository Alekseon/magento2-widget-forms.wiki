## Goals
<ul>
<li>"Ask About Product" form on all product pages.</li>
<li>Email input displayed only for guests</li>
<li>Connect currently viewed product with question</li>
</ul>

<table><tr><td>
<img src="https://i.imgur.com/wNUGa7k.png"/>
</td></tr></table>

YouTube video presentation: <a href="https://www.youtube.com/watch?v=0JoRBGZZMK4">https://www.youtube.com/watch?v=0JoRBGZZMK4</a>

## 1. Create Ask About Product Form

To create form go to Content -> Elements -> Manage Custom Forms, and add <strong>New Form</strong>.

In <strong>General</strong> tab set form properties:
<ul>
<li><strong>Title</strong> - lets name it "Ask About Product"</li>
<li><strong>Can use as frontend widget</strong> - set to <strong>yes</strong>, we want to use this form on frontend.</li>
</ul>

<table><tr><td>
<img src="https://i.imgur.com/47SRxe5.png"/>
</td></tr></table>

Add fields in <strong>Form Fields</strong> tab.
We need at least 3 fields:
<ul>
<li><strong>Product SKU</strong> - set is as <strong>Text Field</strong> type and required.</li>
<li><strong>Email</strong> - set is as <strong>Text Field</strong> type and required.</li>
<li><strong>Message</strong> - set is as <strong>Text Area</strong> type and required.</li>
</ul>

<table><tr><td>
<img src="https://i.imgur.com/NWi1syR.png"/>
</td></tr></table>

## 2. Place form on Product Page

To place form on product page, You can use native Mangeto widgets mechanism.
Go to Content -> Elements -> Widgets and <strong>Add Widget</strong>

<ul>
<li>As type select <strong>[Alekseon] Widget Form</strong></li>
<li>Select Your theme</li>
<li>Continue</li>
</ul>

<table><tr><td>
<img src="https://i.imgur.com/Utk9RRm.png"/>
</td></tr></table>

Setup storefront properties, add Layout Update to All Product Types.
Select container which You want, for example "Product View Extra Hint" can be good for display form.

<table><tr><td>
<img src="https://i.imgur.com/eElTKL1.png"/>
</td></tr></table>

Widget Options tab
<ul>
<li>Select <strong>Ask about product</strong> form</li>
<li><strong>Hide form title</strong> set to No</li>
<li><strong>Hide form description</strong> set to No</li>
</ul>

<table><tr><td>
<img src="https://i.imgur.com/HTstgKY.png"/>
</td></tr></table>

Save widget.

Now "Ask about product" form is visible on product page.
<br>
(You may need to refresh the cache)

<table><tr><td>
<img src="https://i.imgur.com/XkyQX4M.png"/>
</td></tr></table>

## 3. Product SKU Field

Form is displayed on product page, customer is asking about product from this page. We don't want to display "Product SKU" field.
We can do it by changes in "Product SKU" field configuration.

<ul>
<li>Set <strong>Input Block Type</strong> as <strong>Hidden</strong></li>
<li>Open field Advanced Settings</li>
<li>Set <strong>Default Value</strong> to <strong>Current Product SKU</strong></li>
</ul>

<table><tr><td>
<img src="https://i.imgur.com/BvBWQR9.png"/>
</td></tr></table>

<table><tr><td>
<img src="https://i.imgur.com/VUU73CE.png"/>
</td></tr></table>

## 4. Email Field

We want do display this field only for guests. For logged in customer we want use email address from his account. 

<ul>
<li>Set <strong>Input Block Type</strong> as <strong>Hidden If Has Default Value</strong></li>
<li>Open field Advanced Settings</li>
<li>Set <strong>Input Validator</strong> to <strong>Email Address</strong></li>
<li>Set <strong>Default Value</strong> to <strong>Customer Email</strong></li>
</ul>

<table><tr><td>
<img src="https://i.imgur.com/G8PHGGL.png"/>
</td></tr></table>

<table><tr><td>
<img src="https://i.imgur.com/6BmYN4r.png"/>
</td></tr></table>

## 5. Result

As result we have <strong>Ask about product</strong> on all product pages.
Email address input is visible only for guests. 

<table><tr><td>
<img src="https://i.imgur.com/wNUGa7k.png"/>
</td></tr></table>

In admin panel we can see product sku, customer address and question of submitted forms.

<table><tr><td>
<img src="https://i.imgur.com/EzeThgG.png"/>
</td></tr></table>

Enjoy!