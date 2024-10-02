It is recommended to use VT.NET.DependencyInjection.Extensions package for instantiating VTNet clients => 
[![NuGet](https://img.shields.io/nuget/v/VTNet.DependencyInjection.Extensions.svg?style=flat-square&label=nuget)](https://www.nuget.org/packages/VTNet.DependencyInjection.Extensions/)

After you have installed VT.NET.DependencyInjection.Extensions you can register VTNet clients in a easy way:

By passing API key:

```csharp
builder.Services.AddVTFilesClient("<api-key>");
```

Or by adding a VTConfiguration section to your appsettings.json:

```json
{
   "VTConfiguration": {
       "ApiKey": "<api key>",
       "Url": "<api url>"
   }
}
```

And passing instance of the IConfiguration:

```csharp
builder.Services.AddVTFilesClient(configuration);
```