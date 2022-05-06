[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/VVAnoA9E8T0/0.jpg)](https://youtu.be/VVAnoA9E8T0)

*Click on the screenshot above to go to the video on YouTube and watch the tutorial*

1. Log in to your Plesk panel as an administrator with your login credentials.
2. If you have not yet installed the Docker extension, first select the link "Extensions" in the navigation menu on the left.
3. Now search for the extension "Docker" in the following window and start the installation. The free version is sufficient!
4. After the extension has been installed, open it and enter "dwwe" in the search field to search for Docker images.
5. In the next step, select the image you want to install from the search results "dwwe/tsi".
> Excursus on the terms images:
> latest/stable = Always the latest stable version; 
> beta = Always the latest beta version; 
> Version number/Build= Always the latest version / build of the specified version number (with 1.3 is version > 1.3.0.0 and < 1.4.0.0 or with 1.3.0 is version > 1.3.0.0 and < 1.4.0.0).
6. After the corresponding image has been added and started, you can call up the container either via a port you have specified yourself or via the link in the details menu on the right-hand side.
> Tip on the settings of the container: In the settings of the respective image under the tab "Settings" you can specify various options, among other things you can set the paths "\var\www\html\data, \var\www\html\logs and \var\www\html\config ". This has the advantage that the data in your container is retained even if you "Recreate". Rather, you can use the "Recreate" option to update the TSI and no data is lost.
7. If you have not yet installed the TSI, then follow the installation process.