Template variables can be used to display form values in email templates or on success message.

Available variables:
- <strong>Form title</strong>
- <strong>Field label</strong>
- <strong>Field value</strong>.

(Package <a href="https://github.com/Alekseon/magento2-custom-forms-frontend">magento2-custom-forms-frontend</a> is required)
<br>
If you want to add those values, you can use the following variables:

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