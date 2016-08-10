<img src='http://screencast.com/t/yykAAHYv2c2' alt='Architecture Overview' />

#Client
Manage Endpoints, authentication, and core logic for manipulating an API
##Namespace
SugarAPI\SDK\Client\

##Interface
SugarAPI\SDK\Client\Interfaces\ClientInterface

##Methods
###setServer($server)
Set the server property on the Client object. Server property is used to define the API Url Property.
####Arguments
| Name  | Type | Description |
| ----- | ---- | ----------- |
| <code>$server</code>  | ___string___ | The server URL where the API resides  |
####Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Client Object for method chaining  |

###setCredentials(array $credentials)
Set the Authentication Credentials being used by the Client Object to authenticate to the API
####Arguments
| Name  | Type | Description |
| ----- | ---- | ----------- |
| <code>$credentials</code>  | ___array___ | Array of credentials required for the API  |
####Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Client Object for method chaining  |


####login()
<code>@return boolean</code> Whether or not Login was successful.<br>
<code>@throws SugarAPI\SDK\Exception\AuthenticationException</code> If error occurs during Login.<br>
Call the necessary logic to Login to the API.
####logout()
<code>@return boolean</code> Whether or not Logout was successful.<br>
<code>@throws SugarAPI\SDK\Exception\AuthenticationException</code> If error occurs during Logout.<br>
Call the necessary logic to Logout of the API.
####refreshToken()
<code>@return boolean</code> Whether or not Refresh of Auth Token was successful.<br>
<code>@throws SugarAPI\SDK\Exception\AuthenticationException</code> If error occurs during Refresh<br>
Call the necessary logic to Refresh the Authentication Token with the API
####registerEndpoint($function,$Endpoint)
<code>@param string $function</code> Name of the <br>
<code>@throws SugarAPI\SDK\Exception\AuthenticationException</code><br>
####getServer()
####getAPIUrl()
####getCredentials()
####setToken()
####getToken()
####authenticated()
####storeToken()
####getStoredToken()
####removeStoredToken()

####
#Endpoint
Manage Data to be sent to API Endpoint, relative URL to API URL on the Client, and finally manage the Request and Response from the API Endpoint during execution.
##Namespace
SugarAPI\SDK\Endpoint\

##Interface
SugarAPI\SDK\Endpoint\Interfaces\EndpointInterface

###Methods
####setOptions(array $options);
<code>@param array</code><br>
<code>@return self</code><br>
Set any options on the Endpoint, needed to manage the url, data, requests, response any logic really

####setData($data);
<code>@param $data</code><br>
<code>@return self</code><br>
Sets the data on the Endpoint Object, that will be passed to Request Object

####setUrl($url);
<code>@param $url</code><br>
<code>@return self</code><br>
Set the full URL that the Endpoint submits data to

####setRequest(RequestInterface $Request);
<code>@param RequestInterface $Request</code><br>
<code>@return self</code><br>
Set the Request Object used by the Endpoint

####setResponse(ResponseInterface $Response);
<code>@param ResponseInterface $Response</code><br>
<code>@return self</code><br>
Set the Response Object used by the Endpoint

####setAuth($accessToken);
<code>@param mixed</code><br>
<code>@return self</code><br>
Configure authentication on the Endpoint

####authRequired();
<code>@return boolean</code><br>
Check if Authentication is needed

####execute();
<code>@return self</code><br>
Execute the Endpoint Object, by sending the fully configured Request to the API Endpoint.

####getOptions();
<code>@return array</code><br>
Get the options configured on the Endpoint

####getUrl();
<code>@return string</code><br>
Get the full URL being used by the Endpoint

####getData();
<code>@return mixed</code><br>
Get the data URL being used by the Endpoint

####getResponse();
<code>@return ResponseInterface</code><br>
Get the Response Object being used by the Endpoint

####getRequest();
<code>@return RequestInterface</code><br>
Get the Request Object being used by the Endpoint

#Request
Manage Endpoints, authentication, and core logic for manipulating an API
##Namespace
SugarAPI\SDK\Request\

##Interface
SugarAPI\SDK\Client\Interfaces\RequestInterface

###Methods


#Response
Manage the Curl Resource response, and information about the Curl Resource, such as any errors that occurred during processing.
##Namespace
SugarAPI\SDK\Response\

##Interface
SugarAPI\SDK\Client\Interfaces\ClientInterface

###Methods