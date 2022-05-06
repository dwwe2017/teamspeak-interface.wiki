### Sample application for creating and testing a connection via API interface to the Teamspeak interface.
```php
// Include class curl / curl (composer require curl/curl)
require_once "curl/src/Curl/Curl.php";

// Instantiate class
$curl = new \Curl\Curl();

// If you also connect via the HTTPS protocol and you get errors,
// you should first try to activate the following options. Just remove the two
// Slashes at the beginning of each line.
// $curl->setOpt(CURLOPT_RETURNTRANSFER, TRUE); // (optional)
// $curl->setOpt(CURLOPT_SSL_VERIFYPEER, FALSE); // (optional)

// Store client key in variable
$client = "JDJ5JDEwJDJpeTN4bzFKWFNldmhBbXJVRWFLWU9oNXJZUzU1MU4zZlZJWGYuaXpXWmVFWVFGaG5zSHFD";

// Store secret key in variable
$secret = "JDJ5JDEwJFNLUGE4VnFCMmdyeHlnOGNSVzJmUS5kdy9FZVowR0pkMXFIZ1ZkbXhhOHNLUDN0akF1YmlL";

// Send request
$curl->post('https://my.tsi.de/index.php?controller=api&action=api', array(
    'client' => $client,
    'secret' => $secret
));

// Here we check if the connection could be made successfully with cURL and if not we issue the error with echo
if ($curl->error)
{
    echo "cURL Error: " . $curl->error_message;
}
else
{
    // If the connection using cURL was successful, we check whether the interface accepts the request. 
    // To do this we convert the response string into an array using json_decode and check if the field 
    // "valid" is true, if there is not an error, which we output by means of echo and the field "error".
    $response = json_decode($curl->response, true);
    if($response["valid"])
    {
        // If successful, the return value here should be the string "access granted"
        echo $response["response"];
    }
    else
    {
        // If the authentication fails, the error message is displayed here
        echo "API Error: " . $response["error"];
    }
}
```

### Sample application for for the creation of a new TSI user via API interface
```php
// Include class curl/curl (composer require curl/curl)
require_once "curl/src/Curl/Curl.php";

// Instantiate class
$curl = new \Curl\Curl();

// If you also connect via the HTTPS protocol and you get errors,
// you should first try to activate the following options. Just remove the two
// Slashes at the beginning of each line.
// $curl->setOpt(CURLOPT_RETURNTRANSFER, TRUE); // (optional)
// $curl->setOpt(CURLOPT_SSL_VERIFYPEER, FALSE); // (optional)

// Store client key in variable
$client = "JDJ5JDEwJDJpeTN4bzFKWFNldmhBbXJVRWFLWU9oNXJZUzU1MU4zZlZJWGYuaXpXWmVFWVFGaG5zSHFD";

// Store secret key in variable
$secret = "JDJ5JDEwJFNLUGE4VnFCMmdyeHlnOGNSVzJmUS5kdy9FZVowR0pkMXFIZ1ZkbXhhOHNLUDN0akF1YmlL";

// First we create an array with the ids of the virtual server to which the new one
// webuser should get access. These Ids you can, for example, from the
// Get the serverlist in the TSI
$vServers = array("1", "7");

// Here we assign the selected virtual servers the respective instance to which they belong
// and form an array again by mapping the id of the instance to the virtual servers.
// You can also get this Id from the instance overview of the dashboard. It would be here too
// possible to declare multiple instances with multiple vServers
$instance = array("12" => $vServers);

// Now we form a final array by specifying the data of the new webuser
// and assign the previously declared instance as "fixed_virtual_servers".
$new_user = array(
    "username" => "muster",
    "group_id" => 3,
    "init_pw" => "fjoa98fs",
    "first_name" => "Foo",
    "last_name" => "Bar",
    "email" => "foo@bar.de",
    "lang" => "de_DE",
    "fixed_virtual_servers" => $instance
);

// Send request with action parameter "userAdd"
$curl->post('https://my.tsi.de/index.php?controller=api&action=userAdd', array(
    'client' => $client,
    'secret' => $secret,
    'data' => $new_user /*Here we pass the data of the new webuser*/
));

// Here we check whether the connection could be successfully made using CURL and
// if not, we issue the error with echo
if ($curl->error)
{    
    echo "cURL Error: " . $curl->error_message;
}
else
{    
    // If the connection was successful with cURL, we check if the interface is the
    // request accepted. To do this, we convert the answer string into a json_decode
    // array around and check if the field "valid" is true, if there is not an error, the
    // we average echo and the field "error".
    $response = json_decode($curl->response, true);    
    if($response["valid"])    
    {        
        // If successful, the id of the new webuser is displayed here as the return value
        echo $response["response"];    
    }    
    else    
    {        
        // If the authentication fails, the error message is displayed here
        echo "API Error: " . $response["error"];    
    }
}
```

### Sample application for creating a virtual server via API interface
```php
// Include class curl/curl (composer require curl/curl)
require_once "curl/src/Curl/Curl.php";

// Instantiate class
$curl = new \Curl\Curl();

// If you also connect via the HTTPS protocol and you get errors,
// you should first try to activate the following options. Just remove the two
// Slashes at the beginning of each line.
// $curl->setOpt(CURLOPT_RETURNTRANSFER, TRUE); // (optional)
// $curl->setOpt(CURLOPT_SSL_VERIFYPEER, FALSE); // (optional)

// Store client key in variable
$client = "JDJ5JDEwJFcvdWFuNVpnaXJ6SFl6cDAzbTdWUU94TnN0SjFLRmlPeXVUd1h3S3AuZFNWbEZpc2hoT3ku";

// Store secret key in variable
$secret = "JDJ5JDEwJEkuTmFIZWxCQkp2WTdoYzJMYVhsVXViR3hyTzFad05kRi9SZkJIaUlYNDcuSVhEbUxzZTZH";

// Here we declare the Id of the instance of the virtual server we want to represent
$instance_id = 35;

// Here we optionally declare the properties of the new virtual server. Will not be
// pass properties, a virtual server is created using the standard template.
$properties = array(
    'virtualserver_name' => 'Teamspeak 3 Test',
    'virtualserver_maxclients' => 5, 
    // If the virtualserver_maxclients property is not set, the API suspends here
    // for safety reasons always the value 1
    'virtualserver_hostmessage' => 'Welcome',
    'virtualserver_hostbanner_url' => 'https://www.teamspeak-interface.de',
    'virtualserver_hostbanner_gfx_url' => 'https://teamspeak-interface.de/images/banner/468x60_bright_DE.png'
);

// Send request with action parameter "vServerCreate"
$curl->post('https://my.tsi.de/index.php?controller=api&action=vServerCreate', array(
    'client' => $client,
    'secret' => $secret,
    'id' => $instance_id, // Hier übergeben wir die Id der Instanz
    'properties' => $properties // Hier übergeben wir optional den Array mit den gewählten Eigenschaften
));

// Here we check whether the connection could be successfully made using CURL and
// if not, we issue the error with echo
if ($curl->error)
{
    echo "cURL Error: " . $curl->error_message;
}
else
{
    // If the connection using cURL was successful, we check whether the interface is the
    // request accepted. To do this, we convert the answer string into a json_decode
    // array around and check if the field "valid" is true, if there is not an error, the
    // we output via echo and the field "error".
    $response = json_decode($curl->response, true);
    if($response["valid"])
    {
        // If successful, the id of the new virtual server is returned as the return value here.
        echo $response["response"];
    }
    else
    {
        // If the authentication fails, the error message is displayed here
        echo "API Error: " . $response["error"];
    }
}
```

### Sample application for retrieving a pre-made HTML code for embedding a Teamspeak 3 viewer
```php
// Include class curl / curl (composer require curl/curl)
require_once "curl/src/Curl/Curl.php";

// Instantiate class
$curl = new \Curl\Curl();

// If you also connect via the HTTPS protocol and you get errors,
// you should first try to activate the following options. Just remove the two
// Slashes at the beginning of each line.
// $curl->setOpt(CURLOPT_RETURNTRANSFER, TRUE); // (optional)
// $curl->setOpt(CURLOPT_SSL_VERIFYPEER, FALSE); // (optional)

// Store client key in variable
$client = "JDJ5JDEwJFcvdWFuNVpnaXJ6SFl6cDAzbTdWUU94TnN0SjFLRmlPeXVUd1h3S3AuZFNWbEZpc2hoT3ku";

// Store secret key in variable
$secret = "JDJ5JDEwJEkuTmFIZWxCQkp2WTdoYzJMYVhsVXViR3hyTzFad05kRi9SZkJIaUlYNDcuSVhEbUxzZTZH";

// Here we declare the id of the instance of the virtual server we want to represent
$instance_id = 47;

// Here we declare the id of the virtual server we want to represent
$virtual_server_id = 7;

// Send request with action parameter "vServerViewGet"
$curl->post('https://my.tsi.de/index.php?controller=api&action=vServerViewGet', array(
    'client' => $client,
    'secret' => $secret,
    //'flags' => true, // Zeigt die Länderflaggen der jeweiligen Clients an (optional)
    //'style' => "old", // Zeigt den Viewer im gewohnen TS3-Stil (optional)
    'id' => $instance_id, // Hier übergeben wir die Id der Instanz
    'sid' => $virtual_server_id // Hier übergeben wir die Id des virtuellen Servers
));

// Here we check whether the connection could be successfully made using CURL and
// if not, we issue the error with echo
if ($curl->error)
{
    echo "cURL Error: " . $curl->error_message;
}
else
{
    // If the connection was successful with cURL, we check if the interface is the
    // request accepted. To do this, we convert the answer string into a json_decode
    // array around and check if the field "valid" is true, if there is not an error, the
    // we output via echo and the field "error".
    $response = json_decode($curl->response, true);
    if($response["valid"])
    {
        // If successful, the return value here is the Teamspeak 3 Viewer in the form of a ready-made
        // output HTML strings that you only have to spend using "echo".
        echo $response["response"];
    }
    else
    {
        // If the authentication fails, the error message is displayed here
        echo "API Error: " . $response["error"];
    }
}
```