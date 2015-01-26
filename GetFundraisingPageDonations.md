# GetFundraisingPageDonations
## C# Usage
```csharp
var response = client.Page.RetrieveDonationsForPage("page-short-name");
if (response.Donations != null)
            {
                foreach (var donation in response.Donations)
                {
                    var donationAmount = donation.Amount;
                }
            }
``` 
## PHP Usage
```php
$response = $client->Page->RetrieveDonationsForPage("page-short-name");

echo $response->id;

foreach ($response->donations as $key){
	echo $key->amount;
	echo "\n";	
	echo $key->currencyCode;
}
```