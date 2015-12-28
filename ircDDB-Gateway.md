# Overview
The ircDDB gateway software facilitates linking nodes/repeaters together locally and through the Internet utilizing callsigns for routing of traffic. [ircDDB Yahoo! group](https://groups.yahoo.com/neo/groups/ircDDBGateway/info)

The gateway provides access to the ircDDB network to allow for real-time callsign and repeater routing via [ircDDB and CCS](https://github.com/dl5di/OpenDV/wiki/Call-Routing-CSS-ircDDB), as well as linking to [DExtra, DCS, and D-Plus reflectors](https://github.com/dl5di/OpenDV/wiki/Gateway-Linking---Reflectors). 

If D-Plus is enabled with the gateway then it authenticates itself with the official D-Plus server to ensure proper access to D-Plus reflectors and gateways. 

The gateway can interface to the [APRS](https://github.com/dl5di/OpenDV/wiki/D-APRS) network to pass on data from D-Star users who have GPS or GPS-A mode enabled on their radios, it may also be interfaced to the [D-RATS](https://github.com/dl5di/OpenDV/wiki/D-RATS) software. The gateway includes five servers which run alongside the gateway functionality. [STARnet Digital](https://github.com/dl5di/OpenDV/wiki/StarNET-Digital-Server), [ParrotController](https://github.com/dl5di/OpenDV/wiki/Parrot-Controller), [Time Server](https://github.com/dl5di/OpenDV/wiki/Time-Server), [Timer Controller](https://github.com/dl5di/OpenDV/wiki/Timer-Control) * List the others

Additionally [dashboards](https://github.com/dl5di/OpenDV/wiki/Gateway-Dashboards) and [Remote Control](https://github.com/dl5di/OpenDV/wiki/Remote-Control-Application) can enhance..

## Hardware
The ircDDB Gateway is designed to be used both with the repeaters based on non-Icom hardware (homebrew repeaters or PC-Repeater software packages as part of this project), and also with Icom repeater hardware (ID-RP2C, IP-RP2000VC etc). This software is not a replacement per-say of the Icom RS-RP2C (G2) software but a open alternative to the software. Indeed it is possible to run a system with the gateway that contains a combination of both Icom and homebrew hardware in almost any permutation.

## ircDDB Registration
burb about what is ircDDB Call routing

In order to use the ircDDB Gateway or StarNET Server fully, it needs to be registered with, and logged into, the ircDDB network. This network is only available to properly licensed repeaters, which in most countries also implies the issuing of a special permit and maybe a special callsign for the gateway also. Once this has been issued register with the ircDDB network via http://regsrv.ircddb.net and follow the instructions on that page. In the USA a club callsign is required for the gateway and repeaters.

Audio routing via CCS is available to all gateways and has no restrictions on its use.

## Install Package (Linux)

### Debian
    cd /tmp
    wget http://repo1.ham-digital.net/debian/dl5di.pk 
    sudo apt-key add dl5di.pk 
    cd ~
    sudo curl http://repo1.ham-digital.net/raspbian/opendv.list -o /etc/apt/sources.list.d/opendv.list
    sudo apt-get update 
    sudo apt-get upgrade 


## Build Code from Source

### Install Dependency

### Debian 

    sudo apt-get update 
    sudo apt-get upgrade 
    sudo apt-get install build-essential libwxgtk2.8-dev portaudio19-dev python-serial wiringPi libusb-1.0-0-dev chkconfig

To pull for the first time

    git clone https://github.com/dl5di/OpenDV.git

To update to latest code

    cd ~/OpenDV
    git pull

Compile

    cd ~/OpenDV/ircDDBGateway
    make
    sudo make install

## Binary for Windows32

There are binary files for windows available from the files section of the [ircDDB Yahoo! group](https://groups.yahoo.com/neo/groups/ircDDBGateway/info) 

## Next Steps
* Configure [Call Routing](https://github.com/dl5di/OpenDV/wiki/Call-Routing)
* [Update Firewall Ports](https://github.com/dl5di/OpenDV/wiki/Firewall-Port-Fowarding)








