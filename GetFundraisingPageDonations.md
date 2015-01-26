# GetFundraisingPageDonations
## C# Usage
 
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