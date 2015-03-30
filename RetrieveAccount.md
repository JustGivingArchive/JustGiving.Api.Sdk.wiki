SDK examples for the [RetrieveAccount](https://api.justgiving.com/docs/resources/v1/Account/Retrieve) endpoint.

## C# Usage
```csharp
var response = client.Account.RetrieveAccount();
var accountEmail = response.Email;
var accountFirstName = response.FirstName;
```
## PHP Usage
```php
$response = $client->Account->AccountDetails();
if($response->email != null)
{
$accountDetails = $response;
echo $accountDetails->email;
echo $accountDetails->firstName;
}
```