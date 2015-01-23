# AccountRegistration
## C# Usage
## PHP Usage
```php
include_once 'ApiClients/Model/CreateAccountRequest.php';
$request = new CreateAccountRequest();
$request->email = "test+".$uniqueId."@test.com";
$request->firstName = "first".$uniqueId;
$request->lastName = "last".$uniqueId;
$request->password = "testpassword";
$request->title = "Mr";
$request->address->line1 = "testLine1".$uniqueId;
$request->address->line2 = "testLine2".$uniqueId;
$request->address->country = "United Kingdom";
$request->address->countyOrState = "testCountyOrState".$uniqueId;
$request->address->townOrCity = "testTownOrCity".$uniqueId;
$request->address->postcodeOrZipcode = "M130EJ";
$request->acceptTermsAndConditions = true;
$response = $client->Account->Create($request);
```