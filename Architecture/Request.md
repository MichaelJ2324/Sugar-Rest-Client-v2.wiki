# Namespace
SugarAPI\SDK\Request\

# Interface
SugarAPI\SDK\Request\Interfaces\RequestInterface

# Abstracts
SugarAPI\SDK\Request\Abstracts\AbstractRequest

This Abstract Request implementation, has some default CURL Options configured for the CURL Resource. The following options care set on the CURL Resource for most implementations unless configured otherwise.

|Option | Value | Description |
| ----- | ----- | ----------- |
| <code>CURLOPT_HTTP_VERSION</code> | CURL_HTTP_VERSION_1_0 | 
| <code>CURLOPT_HEADER | TRUE | Include the Header in the response body |
| <code>CURLOPT_SSL_VERIFYPEER | FALSE | Turn off SSL Certificate Verification, so that self generated SSL Certs can work with REST PHP Client and to ensure compatibility with most platforms. |
| <code>CURLOPT_RETURNTRANSFER | TRUE  | Tells Curl to return the Response on execution |
| <code>CURLOPT_USERAGENT | Sugar-REST-PHP-Client | The User Agent on each request |

## Methods
The following method descriptions align with the abstract implementation on the <code>AbstractRequest</code> Class.
### setType($type);
Set the HTTP Method the Request object will use
#### Arguments
|           Name        |     Type     |            Description                |
| --------------------- | ------------ | ------------------------------------- |
| <code>$type</code>  | ___string___ | The HTTP Request Method (GET,POST,PUT,DELETE etc.)  |
#### Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Request Object for method chaining  |
    
### getType();
Get the HTTP Method of the Request object
#### Returns
| Type | Description |
| ---- | ----------- |
| ___string___ | The HTTP Request Method  |

### setBody($array);
Set the Body to Request
#### Arguments
|           Name        |     Type     |            Description                |
| --------------------- | ------------ | ------------------------------------- |
| <code>$body</code>  | ___mixed___ | The request body/payload that is to be submitted by the request  |
#### Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Request Object for method chaining  |

### getBody();
Get the Body on the request
#### Returns
| Type | Description |
| ---- | ----------- |
| ___mixed___ | The body of the request  |

### addHeader($name, $value);
Add a Header to the Request Headers property, doesn't set the CURL Headers Option until Sending
#### Arguments
|           Name        |     Type     |            Description                |
| --------------------- | ------------ | ------------------------------------- |
| <code>$name</code>  | ___string___ | The name of the HTTP Header  |
| <code>$value</code>  | ___string___ | The value of the HTTP Header  |
#### Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Request Object for method chaining  |

### setHeaders(array $array);
Sets the Headers on the Curl Request object, called during Sending. Appends to Request Headers property using the above <code>addHeader()</code> method
#### Arguments
|           Name        |     Type     |            Description                |
| --------------------- | ------------ | ------------------------------------- |
| <code>$headers</code>  | ___array___ | An associative array containing the Headers to be set on the Curl resource |
#### Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Request Object for method chaining  |


### getHeaders();
Get the Headers configured on the Request Object
#### Returns
| Type | Description |
| ---- | ----------- |
| ___array___ | The array of Headers on the Request  |

### getCurlObject();
Retrieve the CURL resource being used by the Request Object
#### Returns
| Type | Description |
| ---- | ----------- |
| ___resource___ | The CURL resource  |

### setOption($option, $value);
Set an Option on the Curl Resource. Stores array of options on the 'options' property on the Object as well
#### Arguments
|           Name        |     Type     |            Description                |
| --------------------- | ------------ | ------------------------------------- |
| <code>$option</code>  | ___string___ | A [CURL Option](http://php.net/manual/en/function.curl-setopt.php) to be configured on the CURL resource|
| <code>$value</code>  | ___string___ | The value for the CURL Option  |
#### Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Request Object for method chaining  |

### getOptions();
Get the list of Options set on the Curl Resource
#### Returns
| Type | Description |
| ---- | ----------- |
| ___array___ | The options configured on the CURL Resource  |
@return array

### setURL($url);
Set the URL on the Request Object
#### Arguments
|           Name        |     Type     |            Description                |
| --------------------- | ------------ | ------------------------------------- |
| <code>$url</code>  | ___string___ | The URL of where the request will be sent |
#### Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Request Object for method chaining  |

### getURL();
Get the URL configured on the Request Object
#### Returns
| Type | Description |
| ---- | ----------- |
| ___string___ | The URL configured on the Request Object  |

### send();
Execute the Curl Request. Before sending, Headers are added to the Curl Object, based on the Headers array configured on the Request Object
#### Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Request Object for method chaining  |

### getCurlResponse();
Get the raw CURL Response Object generated by the CURL resource
#### Returns
| Type | Description |
| ---- | ----------- |
| ___CURL Response Resource___ | The response received by CURL resource  |

### start();
Initialize Curl Resource, called during constructor of Request Object
#### Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Request Object for method chaining  |

### close();
Close the Curl Resource
#### Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Request Object for method chaining  |

### reset();
Close and Restart the Curl Resource
#### Returns
| Type | Description |
| ---- | ----------- |
| ___self___ | The current Request Object for method chaining  |

### getCurlStatus();
Get the Status of the Curl Object. Statuses are Initialized, Sent or Closed
#### Returns
| Type | Description |
| ---- | ----------- |
| ___string___ | Returns the current status of the CURL resource  |

# Implementations
There are six (6) implementations of the Request Object that represent the most common request methods for REST APIs

| Name | Description |
| -----| ----------- |
| <code>SugarAPI\SDK\Request\GET</code> | A class tailored to the HTTP GET Request implementation, specifically for JSON data |
| <code>SugarAPI\SDK\Request\POST</code> | A class tailored to the HTTP POST Request implementation, specifically for JSON data |
| <code>SugarAPI\SDK\Request\PUT</code> | A class tailored to the HTTP PUT Request implementation, specifically for JSON data |
| <code>SugarAPI\SDK\Request\DELETE</code> | A class tailored to the HTTP DELETE Request implementation, specifically for JSON data |
| <code>SugarAPI\SDK\Request\GETFile</code> | A class tailored to retrieving a File via a GET Request. Extends the GET class listed above, but removes the default headers configured on the request |
| <code>SugarAPI\SDK\Request\POSTFile</code> | A class tailored to submitting a File via a POST Request. Extends the POST class listed above, but alters the Headers for multipart/form-data to be submitted |

# Usage
The above Request Objects are utilized by the provided Endpoint Objects. Typically when working with the REST PHP Client, usage of the Request Object will be limited, as the Endpoint Object should be managing it for most scenarios.<br> 
However certain situations arise, that might cause of direct usage of the Request Objects. Some common scenarios that arise are listed below.

## Setting Custom Headers
By default, the GET, POST, PUT and DELETE implementations have a the <code>"Content-Type: application/json"</code> header configured on the Request.<br>
When using a custom Endpoint or Custom client, you may need to alter the headers on the Request. The following code outlines how to alter the Headers:
<pre>
//When working with an Endpoint Object
$Endpoint = $Client->createRecord('Accounts');
$Request = $Endpoint->getRequest();
//Add the header to the Request Object's header property
$Request->addHeader('custom-header','true');
//Set the Headers on the CURL Resource
$Request->setHeaders();
</pre>

The above code, calls <code>setHeaders()</code> after adding the new Header to the Request Object. This isn't exactly necessary, since the <code>setHeaders()</code> method is called when <code>send()</code> is called on the Request. It was mainly added to the code snippet to show the difference between the two methods.
