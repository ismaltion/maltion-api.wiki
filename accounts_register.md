The account creation route is used to register a new user account in the maltion.com database, which can be used for a more customized experience in services like MNetwork, among others.

Only one Maltion account is required to use any service under the maltion.com domain, meaning you don't need to register for each site to use it.

## `api.maltion.com/register`
The actual route that registers your account.
* Method: **POST**
* Arguments: **(None)**
* Rate limit: **5 times per minute**
* Credentials: **Recommended**
* Body: **`application/json`:**

### JSON body contents
* `username` **(String)**: Unique name for the account. It must not contain spaces and be between 4 and 20 characters long. Characters must be valid original ASCII symbols, and quotes or commas are not allowed. This username will be used to identify the account and also as username for the email address assigned to it, which can be used in MMail.
* `password` **(String)**: Password for the account. It must be between 6 and 64 characters long. You can use way more characters here. When signing in to the account or updating protected information, the system will ask the user to input this string they previously defined. This string is not saved in the database, and instead, a hash of it is.
* `email` **(String)**: A backup email address to send notifications to it or recover the account if access is lost.
* `birthday` **(Date)**: The exact day the owner of the account was born. It was meant to appear in the MNetwork profile of the account, but privacy concerns of Maltion made him never implement it. It's likely it's implemented in a future update as an optional, disabled by default feature.
* `displayName` **(Optional) (Date)**: Name supposed to be shown to other people. While it can contain more characters and even spaces, it ended being unused for technical complications.
* `biography` **(Optional) (String)**: Field where the owner of the account can share information about themselves or place anything they want. This text is publicily visible in their MNetwork profile.
* `country` **(Optional) (String)**: Supposed to be the name of the country where the owner of the account lives. It was meant to appear in the MNetwork profile of the account.
* `invited_by` **(Optional) (String)**: Field provided by the registration form that contains the username of the account of whoever invited the owner of the account, meant to add 1 to their invitation counter. It's used to give away the VIP pass. It's value is cancelled if the IP address of the account or email address is the same to the one who generated it.

### Possible errors
All possible client errors of this route are self-explainatory.

***
* [Back: Ping](accounts_ping)
* [Next: Login and Logoff](accounts_session) 