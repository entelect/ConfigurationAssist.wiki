# Description

Currently ConfigurationAssist only support ConfigurationSections (not ConfigurationGroups). 

Its often convenient to split app/web.config keys into logical groupings. This is where Configuration Sections come in handy. Its long supported feature of .Net but can be a little tedious if you want to strongly type the section.

ConfigurationAssist is here to help remove the CRUD involved in using config sections on strongly typed object.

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
    testPropertyThree="three"/>
  
</configuration>
```
As you can see here we have a configuration section called TestProperties. The type is the fully namespaced reference to the configuration class to be used along with the assembly that class belongs too.

To set up this class we merely add the ConfigurationAssist reference to that project, then create the class as shown below:

```C#
using System.Configuration;
using ConfigurationAssist.CustomAttributes;

namespace CodeSandboxConfigAssistTests
{
    [ConfigurationSectionItem("TestProperties")]
    public class TestConfiguration: ConfigurationSection
    {
        [ConfigurationProperty("testPropertyOne")]
        public string TestPropertyOne { get; set; }

        [ConfigurationProperty("testPropertyTwo")]
        public string TestPropertyTwo { get; set; }

        [ConfigurationProperty("testPropertyThree")]
        public string TestPropertyThree { get; set; }
    }
}
```

There are three things to keep in mind here:
* The class attribute is found in our project ConfigurationAssist.CustomAttributes.ConfigurationSectionItem
* The class MUST inherit from System.Configurations.ConfigurationSection
* The properties must have the System.Configurations.ConfigurationProperty set referencing the attribute names from the config.

That's it, the class is configured, now all we need to do is query it out. There is an Interface for this for if you want to use injection. In the example below though, I will just strongly reference a new instance of it.

To retrieve your configuration settings:
```C#
var configAssistant = new ConfigurationAssist.ConfigurationAssist();

//If you have the ConfigurationSectionItem applied you can just call it like this
var testConfiguration = configAssistant.ConfigurationSection<TestConfiguration>();

//If you didn't apply a ConfigurationSectionItem then you can specify the section name
var testConfiguration = configAssistant.ConfigurationSection<TestConfiguration>("TestProperties");

var value1 = testConfiguration.TestPropertyOne;
var value2 = testConfiguration.TestPropertyTwo;
var value3 = testConfiguration.TestPropertyThree;
```

# Installation

ConfigurationAssist is currently available on NuGet.
```
PM> Install-Package ConfigurationAssist
```
It currently supports the .NET Framework 3.5+

# Upcoming

Next to implement is the ability to map the name of your configuration class to the section name automatically. That way there won't be a need to ever apply ConfigurationSectionItem unless you want a different class name to the section name.