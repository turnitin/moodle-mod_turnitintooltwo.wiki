Please be aware that the **develop branch should not be considered production ready**. Although it contains the latest fixes and features it may contain bugs. It should be avoided in favour of the master branch which is the latest available branch that has been through the QA process. Please make any pull requests you would like to make to the develop branch.

To see what has changed in recent versions of Moodle Direct V2, see the CHANGELOG.

If you would like to contribute to the plugin please see our [[Contributions|Contributions]] page.

If you are having issues, please consult our [[Troubleshooting|Troubleshooting]] page.

# Installation

Before installing these plugins firstly make sure you are logged in as an Administrator and that you are using Moodle 2.6 or higher.

To install, all you need to do is copy all the files into the mod/turnitintooltwo directory on your moodle installation. You should then go to "Site Administration" > "Notifications" and follow the on screen instructions.

To configure the plugin go to "Site Administration" > "Plugins" > "Activity Modules" > "Turnitin Assignment 2" and enter your Turnitin account Id, shared key and API URL.

Note: The API connection URL is different for this package to previous Turnitin plugins. It should be either: 

* https://api.turnitin.com
* https://api.turnitinuk.com
* https://sandbox.turnitin.com