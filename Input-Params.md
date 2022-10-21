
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
