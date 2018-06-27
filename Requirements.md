Below is a list of current requirements for this workflow:
* Jamf Pro
* A Logged In User
* macOS Clients on 10.10.5 or later
* macOS Installer 10.12.4 or later
* `--eraseInstall` option is ONLY supported when ALL of the the following conditions are met:
    * macOS Installer 10.13.4 or later
    * macOS Clients need to be on macOS 10.13 or later
    * macOS Clients need to using APFS
* Configure required USER VARIABLES:
    * `OSInstaller` path (i.e., /Applications/Install macOS High Sierra.app)
    * Target `version` we are deploying (i.e., 10.13.5)
