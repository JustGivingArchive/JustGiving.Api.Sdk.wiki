# GetFundraisingPages
## C# Usage
```csharp
var response = client.Page.ListAll();
``` 
## PHP Usage
```php
$response = $client->Page->ListAll();

foreach ($response as $key ) {
	echo $key->pageId;
	echo "\n";
}
```
