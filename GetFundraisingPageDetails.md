# GetFundraisingPageDetails
## C# Usage
```csharp
var clientConfig = new Api.Sdk.ClientConfiguration("https://api-sandbox.justgiving.com/", "0f938d22", 1);
var client = new JustGiving.Api.Sdk.JustGivingClient(clientConfig);
var page = client.Page.Retrieve("page-short-name-01");
page.Media.Images.Select(x => new
                {
                    Url = x.Url
                });
page.Media.Videos.Select(x => new
                {
                    Url = x.Url
                });
``` 
## PHP Usage
```php
$response = $client->Page->Retrieve("page-short-name-01");

echo $response->pageId;

echo $response->image->url;

foreach ($response->media->images as $key){
	echo $key->url;	
}

foreach ($response->media->videos as $key){
	echo $key->url;	
}
```