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
Function that create an user account in JustGiving
## 2. Charity requests
### 1. GetCharityById
### 2. GetCharityDonations
## 3. Donations requests
### 1. RetrieveDonationDetails
## 4. Event requests
### 1. RegisterEvent
## 5. Fundraising requests
### 1. RegisterFundraisingPage
### 2. GetFundraisingPages
### 3. GetFundraisingPageDetails
### 4. GetFundraisingPageDonations
### 5. UploadImage
### 6. DeleteFundraisingPageImage