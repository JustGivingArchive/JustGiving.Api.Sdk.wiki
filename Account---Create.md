# AccountRegistration
## C# Usage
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