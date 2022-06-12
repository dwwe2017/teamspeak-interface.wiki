The following example script represents the implementation of a simple cronjob that has nothing to do but empty the log directory daily. First of all we create a new file in the directory "src/Cronjobs/" with the name "Test.php".

![](https://github.com/dwwe2017/teamspeak-interface/blob/gh-pages/media/tutorials/Create%20your%20own%20cronjob%20class%20(PHP)/file-test.png)

It should be noted that the file must be given the same name as the class it should later contain. In this case, the file "Test.php" also contains the class "Test". Among other things, the following example script contains declarations and accesses objects that are not explained in the source code. A list of useful features that are inherited from the parent classes and that you can use will be posted as soon as possible.

```php
<?php

// Currently it is not possible to use an alternative NAMESPACE
namespace Cronjobs;

// Declare reference to used classes
use Controllers\CronController;
use Doctrine\ORM\EntityManager;

// Cronjob classes must be a subclass of the class CronController, on the other hand
// these are not accepted by the TSI and do not work
class Test extends CronController
{
    /**
     * Test constructor.
     * @param $basePath //=> You can access $this->basePath on the system path
     * @param EntityManager $em //=> $this->getEntityManager() allows you to access database objects
     */
    public function __construct($basePath, EntityManager $em)
    {
        parent::__construct($basePath, $em);
    }

    /**
     * @param CronExpression $factory //=> This parameter is mandatory
     * This is the method by which we want to empty the log directory daily
     */
    public function clearLogs(CronExpression $factory)
    {
        // The parameter $ factory contains information regarding the given execution times.
        // With $ factory-> isDue () we check if the cronjob is due and we hand over
        // the method the variable $ timezone, which is inherited from the parent class and
        // includes information of the current time zone.
        if($factory->isDue($this->timezone))
        {
            // Here we check if the log directory exists. If so,
            // we delete it and log the process
            !is_dir("logs") || rrmdir("logs") && $this->cronLogging(__FUNCTION__);
        }
    }
}
```

On the whole, that's it. Of course, this is just a relatively simple example, which is only intended to clarify how such a class is structured. To bring the Cronjob now as desired, log in as a Super Administrator in your TSI, change to the TSI settings and click on the menu item "Cronjobs". Having arrived at the cronjob administration, we now want to add the new task. Click on the button "Add Cronjob" in the upper right corner and fill in the fields as shown:

![](https://github.com/dwwe2017/teamspeak-interface/blob/gh-pages/media/tutorials/Create%20your%20own%20cronjob%20class%20(PHP)/9c6e68b7-0e72-4d2b-9f0b-fca5be6c1083.png)

As soon as you have completed all fields, click on the "Save" button at the bottom of the window. If you have done everything right, now appears a success message, if not says the TSI may be what it is. In addition to the well-known crontab formatting (eg * * * * * by minute), you can also use the following parameters for the "Cron time control" field:

* @hourly = every hour
* @daily = daily
* @weekly = weekly
* @monthly = monthly
* @yearly = annually

### EXCURSUS
The methods of a cronjob class have so far been divided into two types, the simple cron jobs, which only need one parameter as in the above mentioned. Example and the extended cronjobs, which in addition to the time information also the node of Teamspeak 3 instances is passed. Here again in detail:

**Simple cronjob method**
```php
    /**
     * @param CronExpression $factory
     * The simple cronjob method only requires one parameter
     */
    public function simpleJob(CronExpression $factory)
    {
        if($factory->isDue($this->timezone))
        {
            // Tasks to be performed
        }
    }
```

**Advanced cronjob method**
```php
    /**
     * @param CronExpression $factory //=> Siehe o. g. Beispiel
     * @param bool|\TeamSpeak3_Node_Host $node_host //=> Instance of the classTeamspeak3_Node_Host
     * @param mixed $node_id //=> Current ID of the passed instance node
     * The extended cronjob method always has to declare three parameters,
     * where these are defined as documented
     */
    public function extendedJob(CronExpression $factory, $node_host = false, $node_id = false)
    {
        $node_host = $node_host instanceof \TeamSpeak3_Node_Host ? $node_host : $this->getCInstance();
        $node_id = is_numeric($node_id) ? $node_id : false;
        if($factory->isDue($this->timezone) && $node_host && $node_id)
        {
            // Tasks to be performed
        }
    }
```

As you can see, the advanced method allows access to the various Teamspeak 3 instances that the cronjob goes through, provided your class has an advanced cronjob method and has been successfully added to the cronjob administration. The various methods you can access with a given instance of the class "Teamspeak3_Node_Host" can be found in the API documentation of the Teamspeak 3 framework under the following link [https://docs.planetteamspeak.c…speak3___node___host.html](https://docs.planetteamspeak.com/ts3/php/framework/class_team_speak3___node___host.html)