From version 1.2.0.23 it is possible to set up your own SMTP server for sending e-mails in the configuration file "config/default-config.php".

1. Go to the "config/" directory and open the "default-config.php" file
2. Now add the following fields to the array of variables "$applicationOptions":

**config/default-config.php**
```php
...,
'smtp' => [
    'host' => 'my.smtp.host',
    'smtpAuth' => false, // or true if SMTP authentication is to take place
    'username' => 'User',
    'password' => 'Geheim',
    'smtpSecure' => "tls", // oder "ssl"
    'port' => 25
],
'mail_settings' => [
    'default_sender_address' => 'admin@tsi.de', // Default address of the sender
    'default_sender_name' => 'TS Interface', // Default name of the sender
    'default_signature' => '' // Standard signature. Appended to every email.
],
...
```
The whole thing should look something like this, of course with the corresponding access and connection data:

![](https://github.com/dwwe2017/teamspeak-interface/blob/gh-pages/media/tutorials/Set%20up%20an%20SMTP%20connection/smtp-example.png)

3. Save your changes and log in to the TSI as Super Administrator
4. Change to the system settings menu and click on the "SMTP Settings" tab

![](https://github.com/dwwe2017/teamspeak-interface/blob/gh-pages/media/tutorials/Set%20up%20an%20SMTP%20connection/smtp-example2.png)

5. Here you can test your settings and refine them.