ircDDBGateway Supports multiple gateway linking and reflector linking to properly allow links inbound make sure your firewall ports are correctly configured to forward to the ircDDBGateway software.

Additionally see the [call routing](https://github.com/dl5di/OpenDV/wiki/Call-Routing) lookup page and the [StarNET] (https://github.com/dl5di/OpenDV/wiki/StarNET-Digital-Server)page

ircDDBGateway supports the following to make sure you have them all working just make sure your host-files are up to date. This can be done multiple ways and will not be covered here specifically. If you can not connect to a particular reflector its recommended that you contact the owner of the reflector or visit the reflector's website to find details for the host file that need updated or changed. Additionally if you run ircDDBGateway software on a "pre-built" image, its likely they maintain a update tool for this function.

ircDDBGateway can read custom *_Hosts.txt files placed in either the /root directory or /home/opendv user directory and use them instead of the defaults

* DExtra X-Reflector

XRFxxx - details http://www.va3uv.com/dextra.htm

uses the DExtra_Hosts.txt to update or edit

    sudo nano /usr/local/etc/DPlus_Hosts.txt

* DCS

DCSxxx - details at

uses the DCS_Hosts.txt to update or edit

    sudo nano /usr/local/etc/DCS_Hosts.txt

* D-Plus

REFxxx - details at

uses the DPlus_Hosts.txt to update or edit

    sudo nano /usr/local/etc/DPlus_Hosts.txt

_____
The ‘klxupdate’ script is provided by gw6wtk and appears on all Western D-Star images since January 2013, this update script also may appear on images built by other providers. You can also install this feature on your own personal build if you wish. Despite it’s title it is not the responsibility of Jonathan Naylor (G4KLX) in any shape or form, any issues with this script are the responsibility Brian gw6wtk.

If your gateway runs on a VK4TUX image, you can run the script openhost.sh to load the latest update of the DExtra_Hosts.txt file also see http://vk4tux.duckdns.org/OD/