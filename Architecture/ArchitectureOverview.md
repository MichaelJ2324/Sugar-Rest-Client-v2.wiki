<img src='./imgs/architecture.png' alt='Architecture Overview' />

#Client
A Client Object does the following:
* Manages the Endpoint Objects and maps them to direct function calls
* Manages the Authentication to the API
  - Provides Login, Refresh, and Logout functions
  - Provides Token management for staying connected to the API
* Manages the URL to the API
<br>
Read detailed descriptions of all included functions and included uses in the [Client](Client) page.

#Endpoint
An Endpoint Object does the following:
* Manages the Endpoint URL relative to the Client's API URL
* Manages the Input data needed for a specific API Endpoint
* Manages the Request and Response Objects used to communicate with the API Endpoint
<br>
Read detailed descriptions of all included functions and included uses in the [Endpoint](Endpoint) page.

#Request
A Request Object, is a wrapper for the PHP Curl functions.  It provides an Object Oriented way of manipulating the Curl Resource
<br>
Read detailed descriptions of all included functions and included uses in the [Request](Request) page.

#Response
A Response Object, utilizes the Curl Resource of a Request Object and parses the Curl Response into a useful object.
<br>
Read detailed descriptions of all included functions and included uses in the [Response](Response) page.