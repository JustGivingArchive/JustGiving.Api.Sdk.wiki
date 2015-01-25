# GetFundraisingPages
## C# Usage
 
## PHP Usage
```php
$response = $client->Page->ListAll();

echo $response->donations[0]->amount;
foreach ($response as $key ) {
	echo $key->pageId;
	echo "\n";
}
```
