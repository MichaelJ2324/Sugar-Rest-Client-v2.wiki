#Namespace
SugarAPI\SDK\Endpoint\

#Interface
SugarAPI\SDK\Endpoint\Interfaces\EndpointInterface

##Methods
###setOptions(array $options);
<code>@param array</code><br>
<code>@return self</code><br>
Set any options on the Endpoint, needed to manage the url, data, requests, response any logic really

###setData($data);
<code>@param $data</code><br>
<code>@return self</code><br>
Sets the data on the Endpoint Object, that will be passed to Request Object

###setUrl($url);
<code>@param $url</code><br>
<code>@return self</code><br>
Set the full URL that the Endpoint submits data to

###setRequest(RequestInterface $Request);
<code>@param RequestInterface $Request</code><br>
<code>@return self</code><br>
Set the Request Object used by the Endpoint

###setResponse(ResponseInterface $Response);
<code>@param ResponseInterface $Response</code><br>
<code>@return self</code><br>
Set the Response Object used by the Endpoint

###setAuth($accessToken);
<code>@param mixed</code><br>
<code>@return self</code><br>
Configure authentication on the Endpoint

###authRequired();
<code>@return boolean</code><br>
Check if Authentication is needed

###execute();
<code>@return self</code><br>
Execute the Endpoint Object, by sending the fully configured Request to the API Endpoint.

###getOptions();
<code>@return array</code><br>
Get the options configured on the Endpoint

###getUrl();
<code>@return string</code><br>
Get the full URL being used by the Endpoint

###getData();
<code>@return mixed</code><br>
Get the data URL being used by the Endpoint

###getResponse();
<code>@return ResponseInterface</code><br>
Get the Response Object being used by the Endpoint

###getRequest();
<code>@return RequestInterface</code><br>
Get the Request Object being used by the Endpoint