#CRUD Methods
Create, Read, Update and Delete records via the Sugar 7 REST API
##createRecord($module)
Create a record in a module.<br>
Utilizes the  [\<module\> - POST](https://support.sugarcrm.com/Documentation/Sugar_Developer/Sugar_Developer_Guide_7.7/Integration/Web_Services/v10/Endpoints/module_POST/) API Endpoint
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
- Login
 - oauth2/token - POST
  <pre>
    $SugarAPI = new \SugarAPI\SDK\SugarAPI();
    $SugarAPI->oauth2Token()->execute($loginParams);
  </pre>
- Refresh Token
 - oauth2/token - POST
  <pre>
    $SugarAPI = new \SugarAPI\SDK\SugarAPI();
    $SugarAPI->oauth2Refresh()->data($loginParams)->execute();
  </pre>
- Logout
 - oauth2/logout - POST
  <pre>
    $SugarAPI = new \SugarAPI\SDK\SugarAPI();
    $SugarAPI->oauth2Logout()->data($loginParams)->execute();
  </pre>
  
#User
- Me
 - me/ - GET
 <pre>
     $SugarAPI = new \SugarAPI\SDK\SugarAPI();
     $SugarAPI->login();
     $SugarAPI->me()->execute();
  </pre>
  
#Relationships
- Create Related
 - \<module\>/:record/link/:relationship - POST
 <pre>
      $SugarAPI = new \SugarAPI\SDK\SugarAPI();
      $SugarAPI->login();
      $SugarAPI->createRelated('Account',$recordID,'contacts')->execute($contactRecord);
  </pre>
- Filter Related Records
 - \<module\>/:record/link/:relationship - GET
 <pre>
      $SugarAPI = new \SugarAPI\SDK\SugarAPI();
      $SugarAPI->login();
      $SugarAPI->filterRelated('Accounts',$recordID,'contacts')->execute($filters);
  </pre>
- Get Related Record
 - \<module\>/:record/link/:relationship/:record_id - GET
 <pre>
      $SugarAPI = new \SugarAPI\SDK\SugarAPI();
      $SugarAPI->login();
      $SugarAPI->getRelated('Accounts',$recordID,'contacts',$contactId)->execute();
  </pre>
- Relate Records
 - \<module\>/:record/link/:relationship/:record_id - POST
 <pre>
      $SugarAPI = new \SugarAPI\SDK\SugarAPI();
      $SugarAPI->login();
      $SugarAPI->linkRecords('Accounts',$recordID,'contacts',$contactId)->execute();
  </pre>
- Unlink Records
 - \<module\>/:record/link/:relationship/:record_id - DELETE
 <pre>
      $SugarAPI = new \SugarAPI\SDK\SugarAPI();
      $SugarAPI->login();
      $SugarAPI->unlinkRecords('Accounts',$recordID,'contacts',$contactId)->execute();
  </pre>
  
#Global Search
- Search Globally
 - search - GET
 <pre>
      $SugarAPI = new \SugarAPI\SDK\SugarAPI();
      $SugarAPI->login();
      $SugarAPI->search()->execute($search);
  </pre>

#Bulk API
- bulk - POST
 <pre>
      $SugarAPI = new \SugarAPI\SDK\SugarAPI('instances.this/Pro/7700/',array('username' => 'admin','password'=>'asdf'));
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
- Upload Files to records, such as Note Records
 - \<module\>/:record/file/:field - POST
 <pre>
     $SugarAPI = new \SugarAPI\SDK\SugarAPI();
     $SugarAPI->login();
     $SugarAPI->attachFile('Notes',$recordID,'filename')->execute('/path/to/file');
 </pre>
- Get Files from records, such as Note Records
 - \<module\>/:record/file/:field - GET
 <pre>
    $SugarAPI = new \SugarAPI\SDK\SugarAPI();
    $SugarAPI->login();
    $SugarAPI->getAttachment('Notes',$recordID,'filename')->execute();
 </pre>
- Delete Files from records, such as Note Records
 - \<module\>/:record/file/:field - GET
 <pre>
    $SugarAPI = new \SugarAPI\SDK\SugarAPI();
    $SugarAPI->login();
    $SugarAPI->deleteFile('Notes',$recordID,'filename')->execute();
 </pre>
 
#Other Methods
- Favorite Records
 - \<module\>/:record/favorite - PUT
 <pre>
     $SugarAPI = new \SugarAPI\SDK\SugarAPI();
     $SugarAPI->login();
     $SugarAPI->favorite($module,$recordID)->execute();
 </pre>
- UnFavorite Records
 - \<module\>/:record/favorite - DELETE
 <pre>
     $SugarAPI = new \SugarAPI\SDK\SugarAPI();
     $SugarAPI->login();
     $SugarAPI->unfavorite($module,$recordID)->execute();
 </pre>
- Ping
 - ping - GET
 <pre>
     $SugarAPI = new \SugarAPI\SDK\SugarAPI();
     $SugarAPI->login();
     $SugarAPI->ping()->execute();
 </pre>