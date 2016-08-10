#Composer
The SugarCRM REST PHP Client is built as a composer package and can be used in two ways:

1. On its own
<pre>
composer require sugarcrm/rest-php-client
</pre>

2. Inside a PHP Projects composer.json File
<pre>
    require: {
        "sugarcrm/rest-php-client": "1.*"
    }
</pre>

Once composer retrieve's the package it will autoload the <code>SugarAPI\SDK</code> namespace to correspond to the <code>src/</code> directory of the Repository, so you can being using the framework in your development.

