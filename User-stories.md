Looking at the system from a user's perspective.

# Project website
* Information about the  project
* Information about the Gaia data releases
  * Gaia DR2 content and schema
  * Gaia EDR3 content and schema
  * Gaia DR3 content and schema


### [Register/Login] button
If not logged in then a [Register/Login] button is diplayed on all pages.

If the user clicks the [Register/Login] button they are directed to the [Login] page

### [Login] page
Option to login via selected OAuth providers.
* [GitHub]
* [Google]
* [...]

User select OAuth login and runs through the OAuth process

    OAuth process results in OAuth identifier
    Select local account linked to OAuth identifier

Known OAuth identifier matches local account, user is 

    Single-use time-limited token generated
    30x redirect to Zeppelin intercept-page with token in the URL


Unknown OAuth identifier
    Intermediate pages ask for additional info

