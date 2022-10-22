Its easy to add additional parameters for fields by di.xml file. Values of this parameters can be used in field templates for customization, validation, etc.

<table><tr><td>
<img src="https://i.imgur.com/RqKwXst.png"/>
</td></tr></table>

Usage in field template:
````
$block->getField()->getInputParam('my_input_param');
````

<strong>Input Params</strong> can be defined for:
<ul>
<li>Input Type</li>
<li>Input Validators</li>
<li>Default Value Providers</li>
</ul>

### Input Type Params 

<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:ObjectManager/etc/config.xsd">

    <type name="Alekseon\AlekseonEav\Model\Attribute\InputTypeRepository">
        <arguments>
            <argument name="frontendInputTypes" xsi:type="array">
                <item name="textarea" xsi:type="array">
                    <item name="input_params" xsi:type="array">
                        <item name="test" xsi:type="array">
                            <item name="label" xsi:type="string">Test</item>
                        </item>
                    </item>
                </item>
            </argument>
        </arguments>
    </type>
</config>
