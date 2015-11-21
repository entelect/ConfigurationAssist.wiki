# Description

Currently ConfigurationAssist only support ConfigurationSections (not ConfigurationGroups). 

Its often convenient to split app/web.config keys into logical groupings. This is where Configuration Sections come in handy. Its long supported feature of .Net but can be a little tedious if you want to strongly type the section.

ConfigurationAssist is here to help remove the CRUD involved in using config sections on strongly typed object.

# How to use it

I have set up some basic examples and explanations in the sub pages:

[1. Sections - Simple](https://github.com/JeremyBOB81/ConfigurationAssist/wiki/1.-Sections---Simple)

[2. Sections - Grouped](https://github.com/JeremyBOB81/ConfigurationAssist/wiki/1.-Sections---Grouped)

[Non-String Values](https://github.com/JeremyBOB81/ConfigurationAssist/wiki/Non-String-Values)

# Features

* Strongly typeing a class to a configuration section see: [1. Sections - Simple](https://github.com/JeremyBOB81/ConfigurationAssist/wiki/1.-Sections---Simple)
* Support for section groups, see: [2. Sections - Grouped](https://github.com/JeremyBOB81/ConfigurationAssist/wiki/1.-Sections---Grouped)
* Support for property types other than string (primitive types) i.e. int, decimal, etc. see: [Non-String Values](https://github.com/JeremyBOB81/ConfigurationAssist/wiki/Non-String-Values)


# Installation

ConfigurationAssist is currently available on NuGet.
```
PM> Install-Package ConfigurationAssist
```
It currently supports the .NET Framework 3.5+

# Upcoming

Not sure yet.