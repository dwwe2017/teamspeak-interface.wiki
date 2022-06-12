
* Download the desired archive from the [release](https://github.com/dwwe2017/teamspeak-interface/releases) area into the desired directory on your web space and unpack it or [clone](https://github.com/dwwe2017/teamspeak-interface/tree/latest) the desired version on your web space
* Open the directory in which the files were extracted in the browser and follow the installation instructions

![](https://github.com/dwwe2017/teamspeak-interface/blob/gh-pages/media/tutorials/Installation%20-%20Step%20by%20step/TSI%20-%20Installation.png)

If you want to use a MySQL database for operation, then create it in parallel and note the access data for the following installation process. Alternatively, you can also use the native SQLite database, but this is not suitable for every application. Here is a little decision-making aid for you:

**There are certain times when SQLite can be more effective than the alternative. Here some examples:**
* Smaller projects that don't require a lot of scalability
* The multiple user access is very low
* If you have to read and write directly from the hard drive because there is no other option
* Development and / or testing environment

**Here are some scenarios in which MySQL is recommended:**
* A high level of multi-user access can be expected
* The application requires a larger database
* The project requires more scalability
* When developing customer-specific solutions

![](https://github.com/dwwe2017/teamspeak-interface/blob/gh-pages/media/tutorials/Installation%20-%20Step%20by%20step/TSI%20-%20Installation%20-%20DB.png)

You might also be interested in: [Correct file and directory permissions](https://github.com/dwwe2017/teamspeak-interface/wiki/Correct-file-and-directory-permissions)