# Example usage of PHP SDK

First of all you have to include JustGivingClient.php to a file where you are going to reffer to our API.

`include_once 'JustGivingClient.php';`

If you have already included JustGivingClient.php, now you can initialize new object of JustGivingClient.

`$client = new JustGivingClient("https://api-sandbox.justgiving.com/", "your app-key", 1, 
	"apiunittest@justgiving.com", "password");
`

**Code above is required to do any request against our API!**

## 1. Account requests
### 1. AccountDetails
Function that retrive currently authenticated user [RetrieveAccount](https://api.justgiving.com/docs/resources/v1/Account/Retrieve)
`$response = $client->Account->AccountDetails();
if($response->email != null)
{
$accountDetails = $response;
echo $accountDetails->email;
echo $accountDetails->firstName;
}
`
### 2. Create
Function that create an user account in JustGiving [AccountRegistration](https://api.justgiving.com/docs/resources/v1/Account/Register)
`include_once 'ApiClients/Model/CreateAccountRequest.php';
$request = new CreateAccountRequest();
$request->email = "test+".$uniqueId."@test.com";
$request->firstName = "first".$uniqueId;
$request->lastName = "last".$uniqueId;
$request->password = "testpassword";
$request->title = "Mr";
$request->address->line1 = "testLine1".$uniqueId;
$request->address->line2 = "testLine2".$uniqueId;
$request->address->country = "United Kingdom";
$request->address->countyOrState = "testCountyOrState".$uniqueId;
$request->address->townOrCity = "testTownOrCity".$uniqueId;
$request->address->postcodeOrZipcode = "M130EJ";
$request->acceptTermsAndConditions = true;
$response = $client->Account->Create($request);
`
## 2. Charity requests
### 1. GetCharityById
Returns charity profile for a given charity id [GetCharityById](https://api.justgiving.com/docs/resources/v1/Charity/GetCharityById)
### 2. GetCharityDonations
Retrieve top 4 recently promoted charity donations [GetCharityDonations](https://api.justgiving.com/docs/resources/v1/Charity/GetCharityDonations)
## 3. Donations requests
### 1. RetrieveDonationDetails
Gets the details of a donation by donationId. [RetriveDonationsDetails](https://api.justgiving.com/docs/resources/v1/Donation/Details)
## 4. Event requests
### 1. RegisterEvent
Creates an event [RegisterEvent](https://api.justgiving.com/docs/resources/v1/Event/RegisterEvent)
## 5. Fundraising requests
### 1. RegisterFundraisingPage
[RegisterFundraisingPage](https://api.justgiving.com/docs/resources/v1/Fundraising/RegisterFundraisingPage)
### 2. GetFundraisingPages
[GetFundraisingPages](https://api.justgiving.com/docs/resources/v1/Fundraising/GetFundraisingPages)
### 3. GetFundraisingPageDetails
[GetFundraisingPageDetails](https://api.justgiving.com/docs/resources/v1/Fundraising/GetFundraisingPageDetails)
### 4. GetFundraisingPageDonations
[GetFundraisingPageDonations](https://api.justgiving.com/docs/resources/v1/Fundraising/GetFundraisingPageDonations)
### 5. UploadImage
[UploadImage](https://api.justgiving.com/docs/resources/v1/Fundraising/UploadImage)
### 6. DeleteFundraisingPageImage
[DeleteFundraisingPageImage](https://api.justgiving.com/docs/resources/v1/Fundraising/DeleteFundraisingPageImage)