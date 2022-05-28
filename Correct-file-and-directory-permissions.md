**Tips and information for a correct configuration**

In our experience, the cause of errors in the most common case is an incorrect configuration of the directory and file permissions. To ensure that the TSI is fully functional, all directories and files, except for .htaccess files, should have the "Read, Write and Execute" rights, because the TSI must be able to overwrite its own files during an auto-update, for example can. As a rule, it has been proven to provide the file and directory permissions with 755 or 777, whereby .htaccess files are expressly excluded here. For security reasons, 644 should be selected for .htaccess files in order to guarantee access to the directories to be protected and to prevent possible manipulation.


**When and why do I need CHMOD 777 instead of 755?**

The problem is as follows, there are file owners and there are processes that may run under another owner. This is often the case with PHP and Apache, e.g. if the files belong to the Linux user while Apache is running as wwwrun. In practice this simply means "try it out!" If Apache and files are running under the same user, 755 is sufficient. If Apache and files are running under different users, 777 will probably be necessary.