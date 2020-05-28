Looking at the system from a user's perspective.

# Project website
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

Option to login with username and password:

    [username]
    [passowrd]
    [Login]

    Check for local account linked to username and encrypted password.

Local account matching username and password found; login complete and user is directed back to originating page.

    Browser is directed back to originating page with
    website session cookie linked to local account.

Option to register with username and password:

    [username]
    [passowrd]
    [Register]





### [Zeppelin] button
All pages have a [Zeppelin] button that links to the Zeppelin site.


