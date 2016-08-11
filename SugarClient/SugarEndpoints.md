The following is the List of Sugar 7 REST API Endpoints that currently can be used with the Sugar REST PHP Client. Please note, that 
although all methods can be used, some API methods may not exist for a particular version of Sugar 7 (i.e. [Bulk](SugarEndpoints#bulk)).<br>

Each Endpoint listed below documents the following:

1. The Method to use on the Client Object to make the API Request.
2. The Arguments (Endpoint Options), which are required for proper execution. 
  * These arguments are used to populate the API Endpoint URL
3. The Execution arguments (Endpoint Data), outline the short-hand form of data that needs to be passed to the Endpoint's <code>execute()</code> method. 
  * The full set of request data that can be passed to any given Endpoint and is listed in the associated SugarCRM API Endpoint documentation. To use the full set of data, please review the [Endpoint](Endpoint) documentation.
4. The Example, shows the usage of the Endpoint and execution with the provided SugarAPI Client.
  * Please review the [Response](Response) documentation for further understanding of how to retrieve and utilize the responses from the API Endpoint after execution.

#CRUD Methods
Create, Read, Update and Delete records via the Sugar 7 REST API
##createRecord($module)
Create a record in a module.<br>
Utilizes the  [\<module\> - POST](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/module_POST/) API Endpoint
###Class
SugarAPI\SDK\Endpoint\POST\Module
###Arguments
| Name | Type | Description |
| ---- | ---- | ----------- |
| $module | ___string___ | The Sugar module you wish to create a record |
###Execution
| Name | Type | Description |
| ---- | ---- | ----------- |
| $record | ___array___ | An associative array defining the module fields and their values for the new record |

###Example
<pre>
$module = 'Accounts';
$record = array(
    'name' => 'Test Account',
    'account_type' => 'Customer'
);
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$SugarAPI->createRecord($module)->execute($record);
</pre>

##getRecord($module,$id)
Retrieve a record from a module by its ID.<br>
Utilizes the [\<module\>/:record - GET](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/modulerecord_GET/) API Endpoint
###Class
SugarAPI\SDK\Endpoint\GET\ModuleRecord
###Arguments
| Name | Type | Description |
| ---- | ---- | ----------- |
| $module | ___string___ | The Sugar module of the record |
| $id | ___string___ | The ID of the record you wish to retrieve |
###Example
<pre>
$module = 'Accounts';
$id = '12345'
$SugarAPI = new \SugarAPI\SDK\SugarAPI();
$SugarAPI->login();
$SugarAPI->getRecord($module,$id)->execute();
</pre>
 
##filterRecords($module)
Retrieve a list of module records, and filter those records using the Filter API.<br>
Utilizes the [\<module\>/filter - POST](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/modulefilter_POST/) API Endpoint
###Class
SugarAPI\SDK\Endpoint\POST\ModuleFilter
###Arguments
| Name | Type | Description |
| ---- | ---- | ----------- |
| $module | ___string___ | The Sugar module you wish to retrieve records from |
###Execution
| Name | Type | Description |
| ---- | ---- | ----------- |
| $filterArgs | ___array___ | An associative array defining the arguments for the Filter API. See above linked article on the API Endpoint for the available arguments |
###Example
<pre>
$module = 'Accounts';
$filterArgs = array(
    'max_num' => 5,
    'offset' => 0,
    'filter' => array(
        'name' => array(
            $contains => 'test'
        )
    ),
    fields => 'id,name,account_type'
);
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$SugarAPI->filterRecords($module)->execute($filterArgs);
</pre>
  
##updateRecord($module,$id)
Update a specific record in a module.<br>
Utilizes the [\<module\>/:record - PUT](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/modulerecord_PUT/) API Endpoint
###Class
SugarAPI\SDK\Endpoint\PUT\ModuleRecord
###Arguments
| Name | Type | Description |
| ---- | ---- | ----------- |
| $module | ___string___ | The Sugar module you wish to update a record in |
| $id | ___string___ | The ID of the record |
###Execution
| Name | Type | Description |
| ---- | ---- | ----------- |
| $record | ___mixed___ | Could be an array or \StdClass Object that defines the record attributes that should be updated |
###Example
<pre>
$module = 'Accounts';
$id = '12345';
$record = array(
    'name' => 'Test updated'
);
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$SugarAPI->updateRecord($module,$id)->execute($record);
</pre>

##deleteRecord($module,$id)
Delete a specific record in a module.<br>
Utilizes the [\<module\>/:record - DELETE](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/modulerecord_DELETE/) API Endpoint
###Class
SugarAPI\SDK\Endpoint\DELETE\ModuleRecord
###Arguments
| Name | Type | Description |
| ---- | ---- | ----------- |
| $module | ___string___ | The Sugar module you wish to delete a record in |
| $id | ___string___ | The ID of the record |
###Example
<pre>
$module = 'Accounts';
$id = '12345';
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$SugarAPI->deleteRecord($module,$id)->execute();
</pre>
 
#Authentication
##oauth2Token()
Login to Sugar REST API and retrieve an OAuth 2.0 Access Token.<br>
Utilizes the [oauth2/token - POST](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/oauth2token_POST/) API Endpoint
###Class
SugarAPI\SDK\Endpoint\POST\OAuth2Token
###Execution
| Name | Type | Description |
| ---- | ---- | ----------- |
| $credentials | ___array___ | An associative array containing the required credentials for the Sugar API. The five properties that should be passed are client_id, client_secret, platform, username and password. |
###Example
<pre>
$credentials = array(
    'client_id' => 'test_client',
    'client_secret' => 'test_secret',
    'platform' => 'base',
    'username' => 'user',
    'password' => 'password'
);
$SugarAPI = new \SugarAPI\SDK\SugarAPI();
$SugarAPI->oauth2Token()->execute($credentials);
</pre>

##oauth2Refresh()
Refresh an OAuth 2.0 authentication token for the Sugar REST API.<br>
Utilizes the [oauth2/token - POST](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/oauth2token_POST/) API Endpoint.
###Class
SugarAPI\SDK\Endpoint\POST\RefreshToken
###Execution
| Name | Type | Description |
| ---- | ---- | ----------- |
| $refreshGrant | ___array___ | An associative array containing the required refresh grant properties for the Sugar API. The properties that should be passed are refresh_token, client_id, and client_secret. |
###Example
<pre>
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$token = $SugarAPI->getToken();
$refreshGrant = array(
    'client_id' => 'test_client',
    'client_secret' => 'test_secret',
    'refresh_token' => $token->refresh_token
);
$SugarAPI->oauth2Refresh()->data($refreshGrant)->execute();
</pre>

##oauth2Logout()
Logout of the Sugar REST API.<br>
Utilizes the [oauth2/logout - POST](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/oauth2logout_POST/) API Endpoint
###Class
SugarAPI\SDK\Endpoint\POST\OAuth2Logout
###Example
<pre>
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$SugarAPI->oauth2Logout()->execute();
</pre>
  
#User
##me()
Gets the Current User.<br>
Utilizes the [me/ - GET](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/me_GET/) API Endpoint
###Class
SugarAPI\SDK\Endpoint\GET\Me
###Example
<pre>
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$SugarAPI->me()->execute();
</pre>
  
#Relationships
##createRelated($module,$id,$relationship_link)
Create a related record and link it to a module.<br>
Utilizes the [\<module\>/:record/link/:relationship - POST](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/modulerecordlinklink_name_POST/) API Endpoint
###Class
SugarAPI\SDK\Endpoint\POST\ModuleRecordRelationship
###Arguments
| Name | Type | Description |
| ---- | ---- | ----------- |
| $module | ___string___ | The Sugar module you wish to relate a record to |
| $id | ___string___ | The ID of the record you are relating to |
| $relationship_link | ___string___ | The name of the relationship link |
###Execution
| Name | Type | Description |
| ---- | ---- | ----------- |
| $record | ___mixed___ | Could be an array or \StdClass Object that defines the record attributes that should be created |
###Example
<pre>
$module = 'Accounts';
$id = '12345';
$relationship_link = 'contacts';
$record = array(
    'first_name' => 'John',
    'last_name' => 'Doe'
);
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$SugarAPI->createRelated($module,$id,$relationship_link)->execute($contactRecord);
</pre>

##filterRelated($module,$id,$relationship_link)
Get a list of related records to a particular module's record. Allows for filtering the related records using the Filter API.<br>
Utilizes the [\<module\>/:record/link/:relationship - GET](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/modulerecordlinklink_name_GET/) API Endpoint
###Class
SugarAPI\SDK\Endpoint\GET\ModuleRecordRelationship
###Arguments
| Name | Type | Description |
| ---- | ---- | ----------- |
| $module | ___string___ | The Sugar module you wish to retrieve related records from |
| $id | ___string___ | The ID of the record you are retrieving the relationship from |
| $relationship_link | ___string___ | The name of the relationship link |
###Execution
| Name | Type | Description |
| ---- | ---- | ----------- |
| $filterArgs | ___array___ | An associative array of the filter arguments used to alter the result set |
###Example
<pre>
$module = 'Accounts';
$id = '12345';
$relationship_link = 'contacts';
$filterArgs = array(
    'max_num' => 5,
    'offset' => 0,
    'fields' => 'id,first_name,last_name',
    'filter' => array(
        'last_name' => array(
            '$contains' => 'test'
        )
    ),
    'order_by' => 'last_name DESC'
);
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$SugarAPI->filterRelated($module,$id,$relationship_link)->execute($filterArgs);
</pre>

##getRelated($module,$id,$relationship_link,$related_id)
Retrieve a record, related to a particular module's record.<br>
Utilizes the [\<module\>/:record/link/:relationship/:record_id - GET]() API Endpoint
###Class
SugarAPI\SDK\Endpoint\GET\ModuleRecordLinkRecord
###Arguments
| Name | Type | Description |
| ---- | ---- | ----------- |
| $module | ___string___ | The Sugar module you wish to retrieve related records from |
| $id | ___string___ | The ID of the record you are retrieving the relationship from |
| $relationship_link | ___string___ | The name of the relationship link |
| $related_id | ___string___ | The ID of the related record |
###Example
<pre>
$module = 'Accounts';
$id = '12345';
$relationship_link = 'contacts';
$related_id = '67890';
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$SugarAPI->getRelated($module,$id,$relationship_link,$related_id)->execute();
</pre>

##linkRecords($module,$id,$relationship_link,$related_id)
Relate two records from different modules based on their ID's and the mutual relationship link.<br>
Utilizes the [\<module\>/:record/link/:relationship/:record_id - POST](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/modulerecordlinklink_nameremote_id_POST/) API Endpoint
###Class
SugarAPI\SDK\Endpoint\POST\ModuleRecordLinkRecord
###Arguments
| Name | Type | Description |
| ---- | ---- | ----------- |
| $module | ___string___ | The Sugar module you wish to retrieve related records from |
| $id | ___string___ | The ID of the record you are retrieving the relationship from |
| $relationship_link | ___string___ | The name of the relationship link |
| $related_id | ___string___ | The ID of the related record |
###Example
<pre>
$module = 'Accounts';
$id = '12345';
$relationship_link = 'contacts';
$related_id = '67890';
$SugarAPI = new \SugarAPI\SDK\SugarAPI();
$SugarAPI->login();
$SugarAPI->linkRecords($module,$id,$relationship_link,$related_id)->execute();
</pre>

##unlinkRecords($module,$id,$relationship_link,$related_id)
Unlink the relationship between two records.<br>
Utilizes the [\<module\>/:record/link/:relationship/:record_id - DELETE](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/modulerecordlinklink_nameremote_id_DELETE/) API Endpoint
###Class
SugarAPI\SDK\Endpoint\DELETE\ModuleRecordLinkRecord
###Arguments
| Name | Type | Description |
| ---- | ---- | ----------- |
| $module | ___string___ | The Sugar module you wish to unlink related records from |
| $id | ___string___ | The ID of the record you are removing the relationship from |
| $relationship_link | ___string___ | The name of the relationship link |
| $related_id | ___string___ | The ID of the related record |
###Example
<pre>
$module = 'Accounts';
$id = '12345';
$relationship_link = 'contacts';
$related_id = '67890';
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$SugarAPI->unlinkRecords($module,$id,$relationship_link,$related_id)->execute();
</pre>
  
#Global Search
##search()
Search all modules of the system for a particular criteria.<br>
Utilizes the [search - GET](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/search_GET/) API Endpoint
###Class
SugarAPI\SDK\Endpoint\GET\Search
###Execution
| Name | Type | Description |
| ---- | ---- | ----------- |
| $searchArgs | ___array___ | An associative array with the Search arguments |
###Example
<pre>
$searchArgs = array(
    'max_num' => 100,
    'offset' => 0,
    'q' => 'test'
);
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$SugarAPI->search()->execute($searchArgs);
</pre>

#Bulk API
##bulk()
The Bulk API allows for multiple requests to be submitted to the API at once, and all of the response returned accordingly.
A typical usage of this, might be to request a specific record, and various relationships all at once.<br>
Utilizes the [bulk - POST]() API Endpoint
###Class
SugarAPI\SDK\Endpoint\POST\Bulk
###Execution
| Name | Type | Description |
| ---- | ---- | ----------- |
| $endpoints | ___array___ | An array of Endpoint Objects |
###Example
<pre>
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$Accounts = $SugarAPI->filterRecords('Accounts')->setData(array('max_num'=> 5));
$Contacts = $SugarAPI->filterRecords('Contacts')->setData(array('max_num'=> 1));
$Notes = $SugarAPI->filterRecords('Notes')->setData(array('max_num'=> 3));
$Leads = $SugarAPI->filterRecords('Leads')->setData(array('max_num'=> 2));
$BulkCall = $SugarAPI->bulk()->execute(array(
      $Accounts,
      $Contacts,
      $Notes,
      $Leads
));
</pre>

#File Manipulation
##attachFile($module,$id,$file_field)
Upload a file to a record. This will add a new file, or overwrite an existing file. Only works on modules that contain a 'file' type field, such as the stock Notes module.<br>
Utilizes the [\<module\>/:record/file/:field - POST]() API Endpoint
###Class
SugarAPI\SDK\Endpoint\POST\ModuleRecordFileField
###Arguments
| Name | Type | Description |
| ---- | ---- | ----------- |
| $module | ___string___ | The Sugar module you wish to attach a file to |
| $id | ___string___ | The ID of the record you are adding the file to |
| $file_field | ___string___ | The name of the "file" type field on the module |
###Execution
| Name | Type | Description |
| ---- | ---- | ----------- |
| $file | ___string___ | The path of the file to be uploaded |
###Example
<pre>
$module = 'Notes';
$id = '12345';
$file_field = 'filename';
$file = '/Users/test/file.txt';
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$SugarAPI->attachFile($module,$id,$file_field)->execute($file);
</pre>

##getAttachment($module,$id,$file_field)
Download attached files from records. Only works on modules that contain a 'file' type field, such as the stock Notes module.<br>
Utilizes the [\<module\>/:record/file/:field - GET]() API Endpoint
###Class
SugarAPI\SDK\Endpoint\GET\ModuleRecordFileField
###Arguments
| Name | Type | Description |
| ---- | ---- | ----------- |
| $module | ___string___ | The Sugar module you wish to attach a file to |
| $id | ___string___ | The ID of the record you are adding the file to |
| $file_field | ___string___ | The name of the "file" type field on the module |
###Execution
| Name | Type | Description |
| ---- | ---- | ----------- |
| $downloadDir | ___string___ | The path of the file to be uploaded |
> ***Note*** This Endpoint utilizes a custom 'downloadTo()' method to set the download directory of the File Attachment, rather than passing data to the 'execute()' method.
> If the download directory is not set, a temp directory is created to store the file using the PHP Temp directory functionality.
> Please review the [File Response](Response#file) documentation for usage on how to retrieve the downloaded file.

###Example
<pre>
$module = 'Notes';
$id = '12345';
$file_field = 'filename';
$downloadDir = '/Users/test/downloads/';
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$SugarAPI->getAttachment($module,$id,$file_field)->downloadTo($downloadDir)->execute();
</pre>

##deleteFile($module,$id,$file_field)
Delete a file from a record. Only works on modules that contain a 'file' type field, such as the stock Notes module.<br>
Utilizes the [\<module\>/:record/file/:field - DELETE](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/modulerecordfilefield_DELETE/) API Endpoint
###Class
SugarAPI\SDK\Endpoint\DELETE\ModuleRecordFileField
###Arguments
| Name | Type | Description |
| ---- | ---- | ----------- |
| $module | ___string___ | The Sugar module you wish to attach a file to |
| $id | ___string___ | The ID of the record you are adding the file to |
| $file_field | ___string___ | The name of the "file" type field on the module |
###Example
<pre>
$module = 'Notes';
$id = '12345';
$file_field = 'filename';
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$SugarAPI->deleteFile($module,$id,$file_field)->execute();
</pre>
 
#Other Methods
##favorite($module,$id)
Mark a module record as a favorite.<br>
Utilizes the [\<module\>/:record/favorite - PUT](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/modulerecordfavorite_PUT/) API Endpoint
###Class
SugarAPI\SDK\Endpoint\PUT\ModuleRecordFavorite
###Arguments
| Name | Type | Description |
| ---- | ---- | ----------- |
| $module | ___string___ | The Sugar module where the record resides |
| $id | ___string___ | The ID of the record you are adding as a favorite |
###Example
<pre>
$module = 'Accounts';
$id = '12345';
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$SugarAPI->favorite($module,$id)->execute();
</pre>

##unfavortie($module,$id)
Unmark a module record as a favorite.<br>
Utilizes the [\<module\>/:record/favorite - DELETE](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/modulerecordfavorite_DELETE/) API Endpoint
###Class
SugarAPI\SDK\Endpoint\DELETE\ModuleRecordFavorite
###Arguments
| Name | Type | Description |
| ---- | ---- | ----------- |
| $module | ___string___ | The Sugar module where the record resides |
| $id | ___string___ | The ID of the record you are adding as a favorite |
###Example
<pre>
$module = 'Accounts';
$id = '12345';
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$SugarAPI->unfavorite($module,$id)->execute();
</pre>

##ping()
Ping the Sugar REST API.<br>
Utilizes the [ping - GET](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/ping_GET/) API Endpoint
###Class
SugarAPI\SDK\Endpoint\GET\Ping
###Example
<pre>
$SugarAPI = new \SugarAPI\SDK\SugarAPI($server,$creds);
$SugarAPI->login();
$SugarAPI->ping()->execute();
</pre>