# Update

In this document the update process of an alertR instance to a newer version is described.


# Table of Contents
[Updating alertR](#updating_alertr)
* [How to update your alertR instance?](#updating_alertr_update)
* [Example on how to update an alertR instance.](#updating_alertr_update_example)
* [How to reset your modified local alertR instance?](#updating_alertr_reset)


<a name="updating_alertr"/>

# Updating alertR


<a name="updating_alertr_update"/>

## How to update your alertR instance?

Since version 0.225, the update process is divided into four steps:

* Stop your local alertR instance (for example via the init.d script if you have installed it).
* Execute "python alertRupdate.py -u" and follow the given instructions.
* If needed, update your local configuration file and, if needed, update all your other alertR instances. The script will warn you before starting the update process if you have to update your local configuration file and/or you have to update all your other alertR instances (see the [Versioning](Versioning) entry for further information).
* Start your updated local alertR instance.

After you have performed these four steps, your local alertR instance is updated to the newest version provided by the repository.

NOTE: The update process will overwrite all files (excluding configuration files) that are different to the ones in the repository. If you have modified files of your local alertR instance, they will be overwritten too. Therefore, backup your modifications before starting the update process.


<a name="updating_alertr_update_example"/>

## Example on how to update an alertR instance.

Here is an example on how to update a local alertR instance. In this example, the current running alertR instance has version 0.300-0 and the newly available is 0.400-0.


```bash

sqall@towel:~/alertR/managerClientConsole$ python alertRupdate.py -u

05/27/2016 19:22:57 INFO: [alertRupdate.py]: Current version: 0.300-0.

WARNING: You are about to make an update that changes the used network protocol. This means that after you have updated this alertR instance you also have to update your alertR server and all your alertR clients in order to have a working system again.
Are you sure you want to continue and update this alertR instance?
(y/n): y

WARNING: You are about to make an update that needs changes in the configuration file. This means that you have to manually update your used configuration file before you can use this alertR instance again.
Are you sure you want to continue and update this alertR instance?
(y/n): y

Please make sure that this alertR instance is stopped before continuing the update process.
Are you sure this alertR instance is not running?
(y/n): y
05/27/2016 19:23:04 INFO: [update.pyc]: Files to modify: 4; New files: 2
05/27/2016 19:23:04 INFO: [update.pyc]: Downloading file: 'lib/globalData.py'
05/27/2016 19:23:05 INFO: [update.pyc]: Download: 100%
05/27/2016 19:23:05 INFO: [update.pyc]: Successfully downloaded file: 'lib/globalData.py'

[...]

05/27/2016 19:23:05 INFO: [alertRupdate.py]: Update finished.

UPDATE FINISHED!
NOTE: Please make sure you update all your alertR instances before you restart this instance.
NOTE: Please make sure you manually update the configuration file of this alertR instance before you restart this instance.

```

As you can see, the update script warns you that you have to update the local configuration file manually, and since the used protocol has changed, you also have to update all other alertR instances on your system. After that is done, you can start this alertR instance again.


<a name="updating_alertr_reset"/>

## How to reset your modified local alertR instance?

If you have modified the code of your local alertR instance and want to change it back to the original code, you can use the update script as well. You just have to use the "force" argument in order to let the update script skip the version checks. This can be done by executing "python alertRupdate.py -u -f".