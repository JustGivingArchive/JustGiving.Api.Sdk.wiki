# GetFundraisingPages
## C# Usage
```csharp
var response = client.Page.ListAll();
var pagesName = response.Select(x => new
                    {
                        PageName = x.PageShortName
                    });
``` 
## PHP Usage
```php
$response = $client->Page->ListAll();

foreach ($response as $key ) {
	echo $key->pageId;
	echo "\n";
}
```
