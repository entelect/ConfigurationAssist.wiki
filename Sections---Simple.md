# Description

A simple section is what I call a section that doesn't belong to a section group.

# Example

Below is an example of a Configuration Section in an app.config.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <section name="TestProperties" type="CodeSandboxConfigAssistTests.TestConfiguration, CodeSandboxConfigAssistTests" />
  </configSections>

  <TestProperties
    testPropertyOne="one"
    testPropertyTwo="two"
    testPropertyThree="three" 
    testPropertyFour="4" 
    testPropertyFiveAndHalf="5.5"/>
  
</configuration>
```
As you can see here we have a configuration section called TestProperties. The type is the fully namespaced reference to the configuration class to be used along with the assembly that class belongs too.

To set up this class we merely add the ConfigurationAssist reference to that project, then create the class as shown below:

```C#
using System.Configuration;
using ConfigurationAssist.CustomAttributes;

namespace CodeSandboxConfigAssistTests
{
    //Note this below attribute it now only necessary if the configuration section has 
    //a different name to your class. If you class name is exactly the same as the section
    //it will automatically map it.
    [ConfigurationSectionItem("TestProperties")]
    public class TestConfiguration: ConfigurationSection
    {
        [ConfigurationProperty("testPropertyOne")]
        public string TestPropertyOne { get; set; }

        [ConfigurationProperty("testPropertyTwo")]
        public string TestPropertyTwo { get; set; }

        [ConfigurationProperty("testPropertyThree")]
        public string TestPropertyThree { get; set; }

        [ConfigurationProperty("testPropertyFour")]
        public int TestPropertyFour { get; set; }

        [ConfigurationProperty("testPropertyFiveAndHalf")]
        public decimal testPropertyFiveAndHalf { get; set; }
    }
}
```

There are three things to keep in mind here:
This example uses what I call a CustomType extraction scenario. Here we have inherited from ConfigurationSection, and because of that we are now required to have the property attributes set. However if you set your type in config to instead be one of the built in handlers such as NameValueSectionHandler, DictionarySectionHandler or SignTagSectionHandler then the rules aren't as strict. Please review our section on [Section Types and Strategies Explained](https://github.com/JeremyBOB81/ConfigurationAssist/wiki/Section-Types-and-Strategies-Explained) for more details.

* [Optional] The class attribute is found in our project ConfigurationAssist.CustomAttributes.ConfigurationSectionItem, it allows us to link the Class to a config section name if the section name is different to the class. If left off it will try resolve the mapping using the class name instead.
* If you are using a CustomType strategy as this example is then:
 * The class must inherit from System.Configurations.ConfigurationSection
 * The properties must have the System.Configurations.ConfigurationProperty set referencing the attribute names from the config. 
* Note that you can use the property attribute with the other strategies. Its helpful if you want to link to an attribute name that is different to your property name. Its also required if you want over override the default value (for non-existent config entries) in the other strategies. However it is sadly REQUIRED for any config that inherits from ConfigurationSection.

That's it, the class is configured, now all we need to do is query it out. There is an Interface for this for if you want to use injection. In the example below though, I will just strongly reference a new instance of it.

To retrieve your configuration settings:
```C#
var configAssistant = new ConfigurationAssist.ConfigurationAssist();

//If you have the ConfigurationSectionItem applied you can just call it like this
//Obsolete - var testConfiguration = configAssistant.ConfigurationSection<TestConfiguration>();
var testConfiguration = configAssistant.ExtractSettings<TestConfiguration>(new CustomTypeSectionExtractionStrategy());

//If you didn't apply a ConfigurationSectionItem then you can specify the section name
//Obsolete - var testConfiguration = configAssistant.ConfigurationSection<TestConfiguration>("TestProperties");
var testConfiguration = configAssistant.ExtractSettings<TestConfiguration>(
    new CustomTypeSectionExtractionStrategy
    {
        FullSectionName = "TestProperties"
    });

var value1 = testConfiguration.TestPropertyOne;
var value2 = testConfiguration.TestPropertyTwo;
var value3 = testConfiguration.TestPropertyThree;
//Below you can see the primitive types
int intValue = testConfiguration.TestPropertyFour;
decimal decimalValue = testConfiguration.testPropertyFiveAndHalf;
```