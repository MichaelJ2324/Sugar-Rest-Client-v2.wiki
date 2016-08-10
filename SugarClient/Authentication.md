#Credentials
There are 6 request arguments that are needed to authenticate to a Sugar 7 REST API via the [oauth2/token](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/oauth2token_POST/) endpoint.
However with the SugarCRM REST PHP Client, only 5 are needed to be configured since the the <code>grant_type</code> is specific to the current OAuth2 action.

The SugarAPI Client is pre-configured with the following credentials.
<pre>
array(
   'client_id' => 'sugar',
   'client_secret' => '',
   'platform' => 'api',
   'username' => '',
   'password' => ''
)
</pre>

The SugarAPI Client is also setup so that the <code>setCredentials()</code> method does not overwrite the credentials stored on the Client, but instead merges the credentials array passed into the method, with the currently configured.
This is outlined in the [Client](Client) architecture overview, however the following code example showcases the usage.

To set the credentials on the SugarAPI Client you can use the following methods:

1. Provide credentials on instantiation
<pre>
$server = 'localhost';
$credentials = array(
    'username' => 'admin'
    'password' => 'password'
);
$SugarClient = new SugarAPI\SDK\SugarAPI($server,$credentials);
<pre>

2. Provide credentials via <code>setCredentials()</code>
<pre>
$server = 'localhost';
$credentials = array(
    'username' => 'admin'
    'password' => 'password'
);
$SugarClient = new SugarAPI\SDK\SugarAPI($server);
$SugarClient->setCredentials($credentials);
<pre>

Both methods shown above will result in the same Client configuration. 
The following code, will output the current authentication credentials on the SugarAPI Client, and for both examples reveal the same settings.

<pre>
$credentials = $SugarClient->getCredentials();
print_r($credentials);
</pre>

***Output***
<pre>
Array (
    'client_id' => 'sugar',
    'client_secret' => '',
    'platform' => 'api',
    'username' => 'admin',
    'password' => 'password'
)
</pre>

#Authentication
There are three main methods on the SugarAPI Client for managing the authentication to the Sugar REST API.

##Login
Once the authentication credentials are configured on the SugarAPI Client, you can use the <code>login()</code> method to authenticate the Sugar REST API.
<pre>
try{
    if ($SugarClient->login()){
        //do stuff
    }
}catch(SugarAPI\SDK\Exception\Authentication\AuthenticationException $ex){
    //catch authentication error
    print $ex->getMessage();
}
</pre>
The <code>login()</code> method utilizes the [OAuth2Token](Endpoints#authentication) Endpoint and if successful authentication occurs with the Sugar REST API, 
stores the authentication token on the Client. Please review the [Token Management](Authentication#token_management) section to understand how the Client utilizes 
the token and understands if the Client is still authenticated.

>Please note, since authentication is crucial to usage of the Sugar REST PHP Client an Exception will be thrown on failure of the OAuth Request.
>The above example illustrates the recommended usage of a try-catch block, to handle any authentication exception that might occur.

##Refresh Token
When using the SugarAPI Client in your code, you may need to refresh the OAuth Token being used, so the client can continue use other Endpoints.
Use the <code>refreshToken()</code> method on the SugarAPI Client to refresh the authentication token. 
<pre>
try{
    if ($SugarClient->refreshToken()){
        //do stuff
    }
}catch(SugarAPI\SDK\Exception\Authentication\AuthenticationException $ex){
    //catch authentication error
    print $ex->getMessage();
}
</pre>
The <code>refreshToken()</code> method utilizes the [OAuth2Refresh](Endpoints#authentication) Endpoint and if successful authentication occurs with the Sugar REST API

#Token Management