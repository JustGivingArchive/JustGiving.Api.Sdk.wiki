The following example charities and code examples should help you get any application up and running. Any questions, please contact @jghackers for support throughout the course of the hack.

# Charities

We have over 15,000 global charities on JustGiving that can accept donations in multiple currencies. Here are some global charities you might want to consider using :

* Demo Charity (charityID = 2050)
* Uncief (181813)
* Oxfam (13441)
* Save The Children (18570)
* MSF (253)

The charityID is required in any donation string as the unique identifier of that charity. If you want to test against our sandbox then please use our Demo Charity (ID = 2050)

[Charity Search API](https://api.justgiving.com/docs/resources/v1/Search/CharitySearch)
[Get Charity Details API](https://api.justgiving.com/docs/resources/v1/Charity/GetCharityById)

# Simple Donation Integration (SDI)

A donation can be pre-constructed via the SDI which will take the donor from your app to JustGiving to make their donation and then back to a URL or AppID of your choosing. This allows you to start and finish the donation journey. You can also then query the donationID for additional data. 

You build and promote a custom link to our donation process with extra parameters on the query string:

* charityID
* amount
* currency
* reference (optional)
* exitURL (optional)

Donor donates on JustGiving after following or being redirected to your link
Donor is redirected based on the query string parameters you supply.
As part of the redirection, the JustGiving Donation ID of the donation that was processed is supplied as a query string parameter, allowing you to request data related to the donation using the JustGiving API.

## Example SDI link
http://www.justgiving.com/4w350m3/donation/direct/charity/181813?amount=50&currency=USD&exitUrl=http%3A%2F%2Fwww.facebook.com%3Fjg?donationId=JUSTGIVING-DONATION-ID

# Querying a donation
Every donation successfully made will have a donationID returned (either via the SDI or in your email receipt) and sometimes the reference you attached to it via the SDI. 

You can query that donation using the Donations [resources](https://api.justgiving.com/docs/resources/v1/Donation)  

# Test card details
You can make test donations on sandbox against any charity. Details on cards to use [here](https://api.justgiving.com/docs/usage#testingYourApplication)