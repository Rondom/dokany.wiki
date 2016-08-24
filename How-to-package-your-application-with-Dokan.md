### Dokan versioning
Dokan adheres to [Semantic Versioning](http://semver.org/)

Given a version number MAJOR.MINOR.PATCH, increment the:
- MAJOR version when incompatible changes in communication between kernel driver and library are made.
- MINOR version when functionality in the library or kernel are added but an older library would still work with the new kernel.
- PATCH version when bug fixes backwards-compatible are made.

MAJOR version is embedded in Dokan library (dokan1.dll) and kernel (dokan1.sys) names.

### Dokan Installer
Dokan Kernel and library use a global device name to communicate. This device name contains the MAJOR version at the end. This make all Dokan MAJOR version can be installed side by side to any different MAJOR Dokan version.
For example, legacy 0.6.0 Dokan can be used on the same system where 1.0.0 Dokan version is installed.

On another side, two dokan installer of the the MAJOR version and different MINOR version cannot be installed side by side. Only one of these installers can be installed.

Dokan installers require a reboot to fully unload and removed the driver. This behavior will be fixed when Dokan supports PnP.

### Dokan applications
Dokan install the library in system32 in purpose to be used by all Dokan applications.

BUT since it is possible that Dokan library will be updated by a another Dokan application, the update will probably break link dependency to your application. Therefore it is highly recommended embedding the dokan1.dll in your application folder.
Doing this will give the ability of your application to run safely on all MAJOR versions equal to the library you embed.

Your installer should install Dokan only if it is not already installed or if you have a newer Dokan version you would like to update it for features and fixes requirements.
Your installer should only remove Dokan if you are sure that no other applications are using it. See https://github.com/dokan-dev/dokany/issues/322

