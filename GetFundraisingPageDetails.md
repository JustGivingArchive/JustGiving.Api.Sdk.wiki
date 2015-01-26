# GetFundraisingPageDetails
## C# Usage
 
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