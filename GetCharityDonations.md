# GetCharityDonations
## C# Usage
 
## PHP Usage
```php
$response = $client->Charity->GetDonations(2357);

foreach ($response->donations as $key ) {
	echo $key->amount;
	echo "\n";
}
```