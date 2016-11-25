Thus far, I've uploaded the nsclient configuration file (.ini).
The field for the password will need to be changed prior to implementation in production.
The password field will also need to be updated in the /etc/nagios/objects/commands.cfg file, as the --password=<> field is part of the command.
Each Windows host will need to utilize the same password in the config file.
Luckily, there aren't really any system specific fields in this file, so it can be pushed out either manually or via SCCM (or embedded in an image) to prevent accidental misconfiguration.
One other field will need to be modified, this is the <allow access from> field that is currently populated with loopback addresses and 192.168.1.5 (the address of the dev system).
