# RegisterEvent
## C# Usage
 
## PHP Usage
```php
include_once 'ApiClients/Model/Event.php';
$event = new Event();
$event->name = "Playing Mario for 48 hours for charity";
$event->description = "This is an event description";
$event->completionDate = "/Date(1437060163998+0100)/";
$event->expiryDate = "/Date(1437060163998+0100)/";
$event->startDate = "/Date(1405696963998+0100)/";
$event->eventType = "OtherCelebration";
$event->location = "Test Location";

$response = $client->Event->Create($event);
echo $response->next->rel;
```