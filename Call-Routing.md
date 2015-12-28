### ircDDB

[ircDDB main page](http://www.ircddb.net/)

[ircDDB Documentation Page](http://db0fhn.efi.fh-nuernberg.de/doku.php?id=projects:dstar:ircddb)

* IRC-Server: group2-irc.ircddb.net  for gateways in North America
* IRC-Server: group1-irc.ircddb.net  for gateways in all other countries

 Support at IRC channel #ircddb on Freenode (http://freenode.net) IRC-network

### CCS
The use of CCS callsign and repeater routing is considerably different from that used by ircDDB which
is itself based on the syntax used by Icom G2 systems. CCS originally only allowed linking by DTMF 
Jonathan Naylor, G4KLX 5 01.05.2013 tones, but a UR call equivalent was added to allow for ease of use by system that didn’t support DTMF, for example the Dummy Repeater.

The idea behind CCS is that each user of CCS has a unique number which is allocated by the XReflector
group in Hamburg, getting a CCS number can be done via their web pages at
http://dcs.xreflector.net/userreg.html and a CCS number for a repeater may be obtained from
http://dcs.xreflector.net/repeaterreg.html

### QuadNet
[QuadNet](https://groups.yahoo.com/neo/groups/QuadNet_ircDDB_Open_Network/info)

Please use our round robbin name for your server.

    rr.openquad.net

Username is your repeater callsign, and password is left blank.

    /etc/ircddbgateway:
    ircddbHostname=rr.openquad.net
    ircddbUsername= your-call
    ircddbPassword=

If your callsign starts with a number put the letter r in front so it would look like this for the call 2e0zzz
 
    /etc/ircddbgateway:
    ircddbHostname=rr.openquad.net
    ircddbUsername= r2e0zzz
    ircddbPassword=

Support Point your IRC chat client to rr.openquad.net, Port 9007