# RetrieveAccount - AccountDetails
## C# Usage
`$response = $client->Account->AccountDetails();
if($response->email != null)
{
$accountDetails = $response;
echo $accountDetails->email;
echo $accountDetails->firstName;
}
`
## PHP Usage
`$response = $client->Account->AccountDetails();
if($response->email != null)
{
$accountDetails = $response;
echo $accountDetails->email;
echo $accountDetails->firstName;
}
`