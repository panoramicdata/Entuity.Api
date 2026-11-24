[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[![NuGet version](https://img.shields.io/nuget/v/Entuity.Api.svg)](https://www.nuget.org/packages/Entuity.Api/)

[![Codacy Badge](https://app.codacy.com/project/badge/Grade/8c9cba64de0e45b7b903a45dc7f8e061)](https://app.codacy.com/gh/panoramicdata/Entuity.Api/dashboard)

# Entuity.Api

> **Need help with APIs or .NET?** Panoramic Data are experts in APIs and .NET, and we can help with your development. [Contact us](https://www.panoramicdata.com/contact-us) or see our [software services](https://www.panoramicdata.com/services/software).

Support for the REST API as documented here:
https://support.entuity.com/hc/en-us/sections/360004560094-Entuity-RESTful-API

Supports .NET 11.0.

## Example Usage
``` C#
var entuityClient = new EntuityClient(new EntuityClientOptions
{
  Url = "https://entuity.example.com/",
  Username = "username",
  Password = "xxxxxxxx",
  UserAgent = "MyApp",
  Logger = s.GetRequiredService<ILogger<EntuityClient>>()
});

var result = await client
  .Inventory
  .GetAllAsync(default);
```
