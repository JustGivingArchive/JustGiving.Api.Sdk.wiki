# GetCharityById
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