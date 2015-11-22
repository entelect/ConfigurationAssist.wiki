# AppSettings Mapping

We have added support for mapping to the appSettings Section. This will allow you to map a class to certain keys in AppSettings. You can map to the key names either by just making your property name the same, or by adding a ```ConfigurationProperty(name)``` attribute to your property.

If you decide to use the ```ConfigurationProperty``` attribute you can also override the default value if the key is not found.

**Note 1.** The system will also perform the necessary primitive casting to your property type for you.

**Note 2.** You can map to only some keys if you want to add "virtual" grouping of your configuration into different configuration files.

# Examples

Here is our appSetting section in our app/web.config.

```xml
<configuration>
 <appSettings>
    <!-- File Config Settings -->
    <add key="MaxFileLength" value="128000000"/>

    <!-- Test Config Settings -->
    <add key="testName" value="AppSettingTest"/>
    <add key="testIntValue" value="42"/>
  </appSettings>  
</configuration>
```

Next we can set up two configuration classes. Once for the File Config Settings, one for the Test Config settings. 

**NOTE:** Unlike the config sections, for appSettings we don't need to inherit from anything. 

```C#
public class FileConfigSettings
{
    // Its not necessary to set a [ConfigurationProperty] as it will 
    // auto map the name of the property if the attribute is not there.
    public long MaxFileLength { get; set; }  

}

public class TestConfigSettings
{
    // If we want to map to a different name in the appSettings we must declare the 
    // ConfigurationProperty attribute
    [ConfigurationProperty("testName")]
    public string TestName { get; set; }

    // Note that the type will automatically convert from string to property type if 
    // possible (mostly for primitives)
    [ConfigurationProperty("testIntValue")]
    public int TestIntValue { get; set; }

    // If the appSetting does not exist, we can get it to default. Note it will auto default 
    // to the primitive default but we can override the primitive default with our own as 
    // shown below. This requires that the ConfigurationProperty name is set though.
    [ConfigurationProperty("minimumDiscount", DefaultValue = 33.33)]
    public decimal MinimumDiscount { get; set; }

    //Nullable types will default to null if there is no appSetting.
    [ConfigurationProperty("nullDouble")]
    public double? NullDouble { get; set; }
}
```

Finally to actually get our configurations we new up an instance of the ConfigurationAssist class (or inject IConfigurationAssist) The call the ExtractSettings<T>() method or the [obsolete] AppSettings<T>() method.

```C#
var configAssist = new ConfigurationAssist();

//New Strategy Approach
var fileConfig = configAssist.ExtractSettings<FileConfigSettings>(new AppSettingExtractionStrategy());
var testConfig = configAssist.ExtractSettings<TestConfigSettings>(new AppSettingExtractionStrategy());

//obsolete but still functional wrapper approach
var fileConfig = configAssist.AppSettings<FileConfigSettings>();
var testConfig = configAssist.AppSettings<TestConfigSettings>();

//We can simply read their properties now.
var defaultMaxFileLength = fileConfig.MaxFileLength; //it will be a long.
var minDiscount = testConfig.MinimumDiscount; //it will be a decimal = 33.33 because the key doesn't exist, so it uses our default.

```

Nice and simple.