Session routes are used to manage the active session of an account. A session is used by the browser to identify you as an user so your future requests are personalized and done as you. Creating a session involves verification of account ownership, to ensure only the owner can create a session, by using their password. Deleting a session is simpler and does not require any verification. 

## `https://api.maltion.com/login`
Route to create sessions. Successful use of the route will result in a session token (a cookie) given to the browser, which can be used with other routes. This route might be slower than the others as the server will need to use significant processing power to generate another hash of the entered password to compare it to the stored hash.
* Method: **POST**
* Arguments: **(None)**
* Credentials: **Recommended**
* Body: **`application/json`:**

### JSON body contents
* `username` **(String)**: The identifier name that was defined when the account was made.
* `password` **(String)**: The defined password of the referenced account by the username. It must be the exact same.

### Possible errors
* **403** - `This account has been temporarily blocked for multiple failed login attempts. Please try again later, or unblock it using the link sent to your email address`: This error can happen for attempting to brute-force the password by trying too many incorrect combinations. It can be solved instantly by entering a code to api.maltion.com/verify-recover-acc, or by waiting some time that increases exponentially as more incorrect attempts are tried.


## `https://api.maltion.com/logoff`
A route that simply erases your current session, if it exists.
* Method: **POST**
* Arguments: **(None)**
* Credentials: **Obligatory**
* Body: **(None)**

### Possible errors
* **400** - `Session token missing` / `Missing session token`: This error can occur if you try logging off without having logged in first. It doesn't need to be solved, as it literally means you already logged off. However, if your browser still shows you have an active session, you can solve this by erasing the session token cookie.

***
* [Back: Account creation](accounts_register)
* [Next: Guest profile creation](accounts_create-guest-profile)