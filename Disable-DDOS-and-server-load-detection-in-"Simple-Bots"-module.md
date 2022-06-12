As of version 1.2.0.13 of the Simple Bots extension, it is possible to deactivate the detection of DDOS and high or critical server load in the configuration file "config/default-config.php" and thus also the associated warning messages.

1. Go to the "config/" directory and open the "default-config.php" file
2. Now add the following fields to the array of variables "$applicationOptions":

**config/default-config.php**
```php
..,
'simple_bot' => [
    'prevent_ddos' => false, 
    'prevent_high_cpu_load' => false
 ],
..
```

The whole thing should look something like this:

![](https://github.com/dwwe2017/teamspeak-interface/blob/gh-pages/media/tutorials/Disable%20DDOS%20and%20server%20load%20detection%20in%20Simple%20Bots%20module/disable%20warn%20messages%20simple%20bot.png)