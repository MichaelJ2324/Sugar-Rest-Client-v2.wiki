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
Manage Endpoints, authentication, and core logic for manipulating an API
##Namespace
SugarAPI\SDK\Client\

##Interface
SugarAPI\SDK\Client\Interfaces\ClientInterface

###Methods
####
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