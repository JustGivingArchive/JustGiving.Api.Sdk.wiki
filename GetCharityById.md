SDK examples for the [GetCharityById](https://api.justgiving.com/docs/resources/v1/Charity/GetCharityById) endpoint.

## C# Usage
```csharp
var response = client.Charity.Retrieve(2050);
var email = response.EmailAddress;
``` 
## PHP Usage
```php
$response = $client->Charity->Retrieve(2050);
if($response != null)
{
$response->name;
$response->description;
if($response->donationDisplayAmounts != null)
{
$response->donationDisplayAmounts[0]->amount;
}
}
```