# Example usage of C# SDK

First of all you have to download JustGiving SDK package from NuGet.org either from website [JustGiving SDK](http://www.nuget.org/packages/justgiving-sdk/) or by command

```powershell
PM> Install-Package justgiving-sdk
```

Then if you have downloaded a JustGiving SDK you have to create an instance of JustGivingClient
```csharp
var client = new JustGiving.Api.Sdk.JustGivingClient("APIKEY");
```
**Code above is required to do any request against our API!**