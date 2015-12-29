If you want others to be able to link inbound to your Hotspot, you will need to configure your router to "port forward" certain ports to the PC that is running the Hotspot application.  While  routers use different terminology and configuration procedures, the concept is similar for all of them.  You will need to dig out your router logon information and (re)learn how to log on to it.  You may not have done this since you first set up your home network.  Check out www.portforward.com for info on how to set up portforwarding on your particular router.
 
When your program connects out to a server on the internet using a special port, your router will remember which PC in the home network used that port, and when an response comes back to that port, your router will send it to that PC.
 
But when a server attempts to connect into your system using a special port, your router won't know which device in your network should handle the message.  That's where port forwarding comes in.  Let's say your router's internal IP address is 192.168.0.1 and the PC running your Hotspot program (DVAR, WinDV, G4KLX etc.) is 192.168.0.17. You know that DPlus linking uses port 20001 via the UPD protocol. You can update your router's port forwarding table to route UDP incoming on port 20001 to address 192.168.0.17.
 
If you like to link into XRF reflectors, you may find linking out to them won't work if you haven't done port forwarding for UDP 30001.

The DCS and DExtra ports ate only used if DCS_LINK or DEXTRA_LINK are used within a group, otherwise it is not used. The Remote Control protocol is disabled by default and does not have a default port number. If the Remote Control protocol is used then the appropriate port number will have to be opened on the firewall/router.

Table needs cleaned up**

Most people will only need to port forward a small subset, typically:

**Name	                Type and Port Number	Description**

Digital Voice Routing	-UDP, 40000	        -For callsign, STARnet Digital Groups, and repeater routing

Digital Data Routing    -TCP, 40001             -For routing Ethernet packets over D-STAR (mostly TCP/IP)

DExtra	                -UDP, 30001	        -DExtra gateway and reflector linking, also used by DEXTRA_LINK if enabled.

DCS	               -UDP, 30051-30059	-DCS gateway and reflector linking, also used by DCS_LINK if enabled.

D-Plus	               -UDP/TCP, 20001-20009	-D-Plus gateway and reflector linking (both UDP and TCP)

CCS	               -UDP, 30061-30065	-CCS callsign or repeater routing

Remote Control	       -UDP, [you choose]       -For the remote control protocol


