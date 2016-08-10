#Namespace
SugarAPI\SDK\Client\

#Interface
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


###login()
Set the Authentication Credentials being used by the Client Object to authenticate to the API
####Arguments
| Name  | Type | Description |
| ----- | ---- | ----------- |
| <code>$credentials</code>  | ___array___ | Array of credentials required for the API  |
####Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Client Object for method chaining  |

###logout()
Set the Authentication Credentials being used by the Client Object to authenticate to the API
####Arguments
| Name  | Type | Description |
| ----- | ---- | ----------- |
| <code>$credentials</code>  | ___array___ | Array of credentials required for the API  |
####Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Client Object for method chaining  |

###refreshToken()
Set the Authentication Credentials being used by the Client Object to authenticate to the API
####Arguments
| Name  | Type | Description |
| ----- | ---- | ----------- |
| <code>$credentials</code>  | ___array___ | Array of credentials required for the API  |
####Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Client Object for method chaining  |

####registerEndpoint($function,$Endpoint)
Set the Authentication Credentials being used by the Client Object to authenticate to the API
####Arguments
| Name  | Type | Description |
| ----- | ---- | ----------- |
| <code>$credentials</code>  | ___array___ | Array of credentials required for the API  |
####Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Client Object for method chaining  |

###getServer()
Set the Authentication Credentials being used by the Client Object to authenticate to the API
####Arguments
| Name  | Type | Description |
| ----- | ---- | ----------- |
| <code>$credentials</code>  | ___array___ | Array of credentials required for the API  |
####Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Client Object for method chaining  |

###getAPIUrl()
Set the Authentication Credentials being used by the Client Object to authenticate to the API
####Arguments
| Name  | Type | Description |
| ----- | ---- | ----------- |
| <code>$credentials</code>  | ___array___ | Array of credentials required for the API  |
####Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Client Object for method chaining  |

###getCredentials()
Set the Authentication Credentials being used by the Client Object to authenticate to the API
####Arguments
| Name  | Type | Description |
| ----- | ---- | ----------- |
| <code>$credentials</code>  | ___array___ | Array of credentials required for the API  |
####Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Client Object for method chaining  |

###setToken()
Set the Authentication Credentials being used by the Client Object to authenticate to the API
####Arguments
| Name  | Type | Description |
| ----- | ---- | ----------- |
| <code>$credentials</code>  | ___array___ | Array of credentials required for the API  |
####Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Client Object for method chaining  |

###getToken()
Set the Authentication Credentials being used by the Client Object to authenticate to the API
####Arguments
| Name  | Type | Description |
| ----- | ---- | ----------- |
| <code>$credentials</code>  | ___array___ | Array of credentials required for the API  |
####Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Client Object for method chaining  |

###authenticated()
Set the Authentication Credentials being used by the Client Object to authenticate to the API
####Arguments
| Name  | Type | Description |
| ----- | ---- | ----------- |
| <code>$credentials</code>  | ___array___ | Array of credentials required for the API  |
####Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Client Object for method chaining  |

###storeToken()
Set the Authentication Credentials being used by the Client Object to authenticate to the API
####Arguments
| Name  | Type | Description |
| ----- | ---- | ----------- |
| <code>$credentials</code>  | ___array___ | Array of credentials required for the API  |
####Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Client Object for method chaining  |

###getStoredToken()
Set the Authentication Credentials being used by the Client Object to authenticate to the API
####Arguments
| Name  | Type | Description |
| ----- | ---- | ----------- |
| <code>$credentials</code>  | ___array___ | Array of credentials required for the API  |
####Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Client Object for method chaining  |

###removeStoredToken()
Set the Authentication Credentials being used by the Client Object to authenticate to the API
####Arguments
| Name  | Type | Description |
| ----- | ---- | ----------- |
| <code>$credentials</code>  | ___array___ | Array of credentials required for the API  |
####Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Client Object for method chaining  |

#Abstracts
There are two Abstract Clients included in the Rest PHP Client Framework. Both abstracts implemtnations of a Rest Client 
are in the following Namespace <code>\SugarAPI\SDK\Client\Abstracts</code>.

| Name | Description |
| <code>AbstractClient</code> | A generic client implementation, that can be extended and altered for use with any Rest API |
| <code>AbstractSugarClient</code> | Extends the <code>AbstractClient</code> and implements all required logic to work strictly with the Sugar 7 REST Api |

#Implementations

#Usage