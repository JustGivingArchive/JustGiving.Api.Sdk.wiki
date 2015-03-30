SDK examples for the [AccountRegistration](https://api.justgiving.com/docs/resources/v1/Account/Register) endpoint.

## C# Usage
```csharp
var createAccountRequest = new Api.Sdk.Model.Account.CreateAccountRequest
            {
                Email = "test@test.com",
                FirstName = "test first name",
                LastName = "test last name",
                Password = "mypassword",
                Title = "Other",
                Address = new Api.Sdk.Model.Address
                {
                    Line1 = "Line1",
                    Line2 = "Line2",
                    Country = "United Kingdom",
                    CountyOrState = "testCountyOrState",
                    TownOrCity = "testTownOrCity",
                    PostcodeOrZipcode = "M130EJ",
                },
                AcceptTermsAndConditions = true
            };
var page = client.Account.Create(createAccountRequest);
```
## PHP Usage
```php
include_once 'ApiClients/Model/CreateAccountRequest.php';
$request = new CreateAccountRequest();
$request->email = "test@test.com";
$request->firstName = "first";
$request->lastName = "last";
$request->password = "testpassword";
$request->title = "Mr";
$request->address->line1 = "testLine1";
$request->address->line2 = "testLine2";
$request->address->country = "United Kingdom";
$request->address->countyOrState = "testCountyOrState";
$request->address->townOrCity = "testTownOrCity";
$request->address->postcodeOrZipcode = "M130EJ";
$request->acceptTermsAndConditions = true;
$response = $client->Account->Create($request);
```