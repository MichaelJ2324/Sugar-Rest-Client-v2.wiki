#Architecture
The same [architecture](Architecture/Overview) used for the entire REST PHP Client is used, however the implementation of that architecture applies a few changes to make usage of the included SugarAPI client more intuitive to the flow of SugarCRM. The changes in implementation are documented below.

##Client
<code>SugarAPI\SDK\SugarAPI</code> extends from <code>SugarAPI\SDK\Client\Abstracts\AbstractSugarClient</code>. The Abstract implementation provided and the SugarAPI implementation provide the following changes from the base Interface:

###Methods
####__construct(string $server, array $credentials = array())
When instantiating the SugarAPI Client, you can pass in the SugarCRM server and OAuth Credentials that will be used to connect to the SugarCRM application.<br>
<code>@param string $server</code><br>
Server can be passed as simply a domain name, or the full REST v10 URL. <br>
<code>@param array $credentials</code><br>
The full array of credential settings is as follows:
<pre>
array(
    'platform' => 'api',
    'client_id' = 'sugar',
    'client_secret' => '',
    'username' => 'admin',
    'password' => 'password'
)
</pre>
By default the included SugarAPI Client uses the following authentication settings
* platform = api
* client_id = sugar
* client_secret = '' (blank)
It is recommended that you configure a new OAuth Key and Secret for the REST PHP Client in your SugarCRM application, as outlined in the [Support Documentation](https://support.sugarcrm.com/Documentation/Sugar_Versions/7.6/Ent/Administration_Guide/System/#Creating_OAuth_Keys).<br>
Since the 3 of the credential settings are configured by default, you can simply pass the Username and Password settings during instantiation of the SugarAPI Client, to allow for ease of use in connecting to your SugarCRM application.<br>
The constructor will automatically register all of the Endpoints provided in the Sugar REST PHP Client, as well as configure the API Url using the provided Server.

####__static__ storeToken(stdClass $token, string $client_id)
The <code>SugarAPI::storeToken</code> static method, uses late static binding, to store OAuth Tokens on the object associated with the client_id specified in the credentials. This allows the object to be utilized, in different parts of code, without having to call the <code>login()</code> method multiple times.

####setToken(stdClass $token)
The <code>setToken()</code> method will configure an "expiration" property on the Object, using the SugarCRM OAuth Token's expires_in property to determine when authentication is no longer valid. The caveat with this is, if a Token is retrieved from storage (such as using the Late Static Binding 'storage' above) the expiration time may not be true to its use. Since the Abstract client was meant to be generic for many uses, this was the simplest implementation to use to cover most use cases. 

####authenticated()
As noted above the default Client comes with an "expiration" property. The <code>authenticated()</code> method checks the expiration property, and returns True or False depending on the current time. Isn't always true if using stored token's.

####setCredentials(array $credentials)
The Abstract Client's <code>setCredentials()</code> method will check the configured client_id setting, and see if their is a Stored Token associated with it, and setup the Token on the Client so that Login is not necessary.<br>
The implemented SugarAPI Client included in the package, allows for partial credentials to be passed and merged with the current credentials array. This is to allow for simply passing 'username' and 'password' to make it simpler to use from the start.

####login()
Since this implementation is for utilizing the SugarCRM REST v10 API, the <code>login()</code> method utilizes the provided OAuth2Token Endpoint. The configured credentials on the Client object are used, and on success the Token will be updated on the Client object appropriately, and finally __boolean__ <code>TRUE</code> will be returned. <br>
When the authentication attempt is not successful, an [Authentication Exception](SugarAPI-Client#authentication-exception) will be thrown. 

####refreshToken()
The RefreshToken Endpoint provided in the package, will be used by the <code>refreshToken()</code> method. The method refreshes the authentication token on the Client, and returns __boolean__ <code>TRUE</code> on success.<br> 
On failure of the refresh token request, an [Authentication Exception](SugarAPI-Client#authentication-exception) will be thrown. 

####logout()
The <code>logout()</code> method, like the above two methods, uses the included OAuth2Logout Endpoint. On success, the Token will be cleared from Storage and from the Client object, and the method will return __boolean__ <code>TRUE</code>. <br>
On failure of the logout request, an [Authentication Exception](SugarAPI-Client#authentication-exception) will be thrown. 

##Endpoints
There are quite a few Endpoints included by default in the Sugar REST PHP Client. You can view all the Endpoints, along with detailed usage instructions, in the [Endpoints](Endpoints) documentation. This section will cover the Abstract Endpoint implementations provided in the Sugar REST PHP Client, that allow for ease of customization.

###AbstractEndpoint
###AbstractGetEndpoint
###AbstractGetFileEndpoint
###AbstractPostEndpoint
###AbstractPostFileEndpoint
###AbstractPutEndpoint
###AbstractDeleteEndpoint

##Request
The [documentation](Architecture#request) on the Request architecture, outlines the majority of how the Request object is used in the Sugar REST PHP Client. However there are a few default settings that exist in the implementation of the Request object, as well as some included Objects for easily building specific types of Requests, without having to write a lot of code.

###AbstractRequest

###HTTP Method Implementations
####GET
####GETFile
####POST
####POSTFile
####PUT
####DELETE

##Response
The [documentation](Architecture#response) on the Response architecture, outlines the majority of how the Response object is used in the Sugar REST PHP Client. There are two included implementation's of the Response object, that aid in getting data from SugarCRM REST v10 API which are utilized by all of the included Endpoints. The following outlines the differences from the standard methods used on the Response Object.

###AbstractResponse
###JSON
###File

##Helper
The Helpers class, provides a few static methods used throughout the Sugar PHP Rest Client, as well as a way to determine the current version of the REST PHP Client.

###Methods
####configureAPIURL(string $server)
Returns a configured API URL based on the provided Server. Example:
<pre>
$apiURL = SugarAPI\SDK\Helpers\Helpers::configureAPIURL('localhost');
echo $apiURL;
</pre>
The above code will output <code>http://localhost/rest/v10/</code>
####getSDKEndpointRegistry()
Returns the Endpoint registry array, that is included in the <code>src/Helpers/registry.php</code> file.
####getSDKVersion()
Returns the current Version of the Sugar REST PHP Client
