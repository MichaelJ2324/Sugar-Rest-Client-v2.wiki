![Architecture Overview](http://screencast.com/t/yykAAHYv2c2)

#Client
Manage Endpoints, authentication, and core logic for manipulating an API
##Namespace
SugarAPI\SDK\Client\

##Interface
SugarAPI\SDK\Client\Interfaces\ClientInterface

###Methods
####setServer()
####setCredentials()
####login()
####logout()
####refreshToken()
####registerEndpoint()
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
Set any options on the Endpoint, needed to manage the url, data, requests, response any logic really
<code>@param array</code>
<code>@return self</code>
####setData($data);
Sets the data on the Endpoint Object, that will be passed to Request Object
<code>@param $data</code>
<code>@return self</code>
####setUrl($url);
Set the full URL that the Endpoint submits data to
<code>@param $url</code>
<code>@return self</code>
####setRequest(RequestInterface $Request);
Set the Request Object used by the Endpoint
<code>@param RequestInterface $Request
<code>@return self</code>
####setResponse(ResponseInterface $Response);
Set the Response Object used by the Endpoint
<code>@param ResponseInterface $Response</code>
<code>@return self</code>
####setAuth($accessToken);
Configure authentication on the Endpoint
@param mixed</code>
<code>@return self</code>
####authRequired();
Check if Authentication is needed
<code>@return boolean</code>
####execute();
Execute the Endpoint Object, by sending the fully configured Request to the API Endpoint.
<code>@return self</code>
####getOptions();
Get the options configured on the Endpoint
<code>@return array</code>
####getUrl();
Get the full URL being used by the Endpoint
<code>@return string</code>
####getData();
Get the data URL being used by the Endpoint
<code>@return mixed</code>
####getResponse();
Get the Response Object being used by the Endpoint
<code>@return ResponseInterface</code>
####getRequest();
Get the Request Object being used by the Endpoint
<code>@return RequestInterface</code>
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