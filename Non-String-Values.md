# Key values other than String

We have added support for primitives other than string. Its been build to be as easy to use as possible without the need for too much interaction from the developer.

To cast your value to a primitive simply set the type of that property to the primitive you want. i.e.:

```C#
public class MyConfigSection : ConfigurationSection
{
    [ConfigurationProperty("name")]
    public string Name { get; set; }

    [ConfigurationProperty("defaultCurrencyValue")]
    public decimal DefaultCurrencyValue { get; set; }

    [ConfigurationProperty("maxQueueSize")]
    public int MaxQueueSize { get; set; }

    [ConfigurationProperty("maxFileLength")]
    public long MaxFileLength { get; set; }
}
```

# Default for key not captured

Built into the ConfigurationSection you can already specify defaults or failover to the "default" default. However we have also added support for nullable primitive casting. So if you don't sepcify a value int he configuration itself, the nullable primitive will be null.

Example: In this example we haven't specified the attributes in the configuration at all.

```C#
public class TestGroupSection : ConfigurationSection
{
    [ConfigurationProperty("nonNullableValue")]
    public int NonNullableValue1 { get; set; } //if not set in config, will return int of 0

    [ConfigurationProperty("nonNullableValue", DefaultValue = 3)]
    public int NonNullableValue2 { get; set; }  //if not set in config, will return int of 3

    [ConfigurationProperty("nullableValue")]
    public int? NullableValue { get; set; } //if not set in config, will return int? of null
}
```