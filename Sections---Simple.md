# Description

A simple section is what I call a section that doesn't belong to a section group.

# Example

Below is an example of a Configuration Section in an app.config.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <section name="TestProperties" type="System.Configuration.SingleTagSectionHandler" />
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
        public decimal TestPropertyFiveAndHalf { get; set; }
    }
}
```

* [Optional] The class attribute is found in our project ConfigurationAssist.CustomAttributes.ConfigurationSectionItem, it allows us to link the Class to a config section name if the section name is different to the class. If left off it will try resolve the mapping using the class name instead.

That's it, the class is configured, now all we need to do is query it out. There is an Interface for this for if you want to use injection. In the example below though, I will just strongly reference a new instance of it.

To retrieve your configuration settings:
```C#
var configAssistant = new ConfigurationAssist.ConfigurationAssist();

//If you have the ConfigurationSectionItem applied you can just call it like this
var testConfiguration = configAssistant.ExtractSettings<TestConfiguration>();

var value1 = testConfiguration.TestPropertyOne;
var value2 = testConfiguration.TestPropertyTwo;
var value3 = testConfiguration.TestPropertyThree;

//Below you can see the primitive types
int intValue = testConfiguration.TestPropertyFour;
decimal decimalValue = testConfiguration.testPropertyFiveAndHalf;
```