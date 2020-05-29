Looking at the system from a user's perspective.

## Main website
### Information pages

* Information about the  project
* Information about the Gaia data releases
  * Gaia DR2 content and schema
  * Gaia EDR3 content and schema
  * Gaia DR3 content and schema


### [Register/Login] button
If not logged in then a [Register/Login] button is displayed on all pages.

If the user clicks the [Register/Login] button they are directed to the [Login] page.

    System remembers this as the originating page.

### [Login] page
Option to login via selected OAuth providers:

    [GitHub]
    [Google]
    [...]

User selects OAuth login and runs through the OAuth process.

    OAuth process results in OAuth identifier.
    Check for local account linked to OAuth identifier.

Local account matching OAuth identifier found; login complete and user is directed back to originating page.

    Browser is directed back to originating page with
    website session cookie linked to local account.

Unknown OAuth identifier; the user is directed to an intermediate page that asks for additional info.

    Create local account linked to OAuth identifier.

When registration complete, user is directed back to originating page.

    Browser is directed back to originating page with
    website session cookie linked to local account.

Option to login with email address and password:

    [email address]
    [password]
    [Login]

    Check for local account linked to email address and encrypted password.

Local account matching email address and password found; login complete and user is directed back to originating page.

    Browser is directed back to originating page with
    website session cookie linked to local account.

No matching account; user returned back to the [login] page.

    Browser is directed back to login page.

Option to register with email address and password:

    [email address]
    [password]
    [Register]

    Check for local account linked to email address.
    Matching account found; browser directed back to registration page with warning message.

    No matching account found; new account created and verification email sent.
    Email sent with one time token in the verification URL.
    Browser directed to completion page with message saying verification email has been sent.




### [Account] page

User account details ...

### [Files] page

File browser view of users space.

### [Zeppelin] button
All pages have a [Zeppelin] button that links to the Zeppelin site.
(this feels a bit lame, needs a better integration)

## Zeppelin login
* The Zeppelin username password login is not used.
* If user is not logged in, all the Zeppelin pages redirect to main website login page.
* Same model as IRIS login to OpenStack Horizon GUI.
* Zeppelin landing URL extracts login token and converts it to user login.
* 301 redirect to Zeppelin with session cookies set.
* Continue with Zeppelin with user logged in.

