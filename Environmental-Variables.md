We need to specify environmental variables for LabRAD Servers to connect to the manager that is not running on the same computer. These are (with sample designation):

* LABRADHOST=192.168.169.254

* LABRADPASSWORD=lab

You should also name your computer something useful:

* LABRADNODE=LaserRoom

The port can also be specified, but we only use the default. Changing the port will break Delphi-based Registry Editor.

* LABRADPORT=7682

### Windows 7

Navigate to ``Control Panel\System and Security\System``. Then add the variables with ``Advanced system settings->Environment variables``

### Ubuntu

These variables are added to ``/etc/environment/`` to make them global or to ``~/.pam_environment`` to make them specific to a given user. You may need to restart for these changes to take effect.

### Mac OS X 10.8 Mountain Lion

These variables are added to  ``/etc/launchd.conf`` in the form

    setenv NAME VALUE