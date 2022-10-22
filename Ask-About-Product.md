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