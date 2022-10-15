Its easy to add custom options source by di.xml file in Your module.

## Code Example

adminhtml/di.xml:

<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:ObjectManager/etc/config.xsd">

    <type name="Alekseon\CustomFormsBuilder\Model\FieldOptionSources">
        <arguments>
            <argument name="optionSources" xsi:type="array">
                <item name="unique_code" xsi:type="array">
                    <item name="label" xsi:type="string">Custom Options</item>
                    <item name="source_model" xsi:type="string">Company\Module\Model\Attribute\Source\CustomOptions</item>
                    <item name="backend_type" xsi:type="string">varchar</item>
                </item>
            </argument>
        </arguments>
    </type>
</config>

Company\Module\Model\Attribute\Source\CustomOptions:

<pre>
class CustomOptions extends \Alekseon\AlekseonEav\Model\Attribute\Source\AbstractSource
{
    public function getOptions()
    {
        return [
            'option1' => 'My option A',
            'option2' => 'My option B',
        ];
    }
}
</pre>

## Result

<table><tr><td>
<img src="https://i.imgur.com/kgXVDrF.png"/>
</td></tr></table>

<table><tr><td>
<img src="https://i.imgur.com/wshy1xc.png"/>
</td></tr></table>