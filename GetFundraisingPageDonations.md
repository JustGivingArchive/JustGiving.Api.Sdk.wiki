# GetFundraisingPageDonations
## C# Usage
```csharp
var response = client.Page.RetrieveDonationsForPage("page-short-name");
            var donations = response.Donations;
            foreach (var donation in donations)
            {
                var donationAmount = donation.Amount;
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