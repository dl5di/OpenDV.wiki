# Overview
The ircDDB gateway software facilitates linking nodes/repeaters together locally and through the Internet utilizing callsigns for routing of traffic. [ircDDB Yahoo! group](https://groups.yahoo.com/neo/groups/ircDDBGateway/info)

The gateway provides access to the ircDDB network to allow for real-time [callsign routing](https://github.com/dl5di/OpenDV/wiki/Call-Routing) and repeater routing. as well as linking to [DExtra, DCS, and D-Plus reflectors](https://github.com/dl5di/OpenDV/wiki/Gateway-Linking---Reflectors). Also the system works with the [StarNET linking/routing](https://github.com/dl5di/OpenDV/wiki/StarNET-Digital-Server)

If D-Plus is enabled with the gateway then it authenticates itself with the official D-Plus server (USTrust) to ensure proper access to D-Plus reflectors and gateways. 

The gateway can interface to the [APRS](https://github.com/dl5di/OpenDV/wiki/D-APRS) network to pass on data from D-Star users who have GPS or GPS-A mode enabled on their radios, it may also be interfaced to the [D-RATS](https://github.com/dl5di/OpenDV/wiki/D-RATS) software. The gateway includes five servers which run alongside the gateway functionality. [STARnet Digital](https://github.com/dl5di/OpenDV/wiki/StarNET-Digital-Server), [ParrotController](https://github.com/dl5di/OpenDV/wiki/Parrot-Controller), [Time Server](https://github.com/dl5di/OpenDV/wiki/Time-Server), [Timer Controller](https://github.com/dl5di/OpenDV/wiki/Timer-Control) * List the others

Additionally [dashboards](https://github.com/dl5di/OpenDV/wiki/Gateway-Dashboards) and [Remote Control](https://github.com/dl5di/OpenDV/wiki/Remote-Control-Application) can enhance..

## Hardware
The ircDDB Gateway is designed to be used both with the repeaters based on non-Icom hardware (homebrew repeaters or PC-Repeater software packages as part of this project), and also with Icom repeater hardware (ID-RP2C, IP-RP2000VC etc). This software is not a replacement per-say of the Icom RS-RP2C (G2) software but a open alternative to the software. Indeed it is possible to run a system with the gateway that contains a combination of both Icom and homebrew hardware in almost any permutation.

## Binary for Windows32

There are binary files for windows available from the 'files' section of the [ircDDB Yahoo! group](https://groups.yahoo.com/neo/groups/ircDDBGateway/info) 

https://groups.yahoo.com/neo/groups/ircDDBGateway/files/Release/
https://groups.yahoo.com/neo/groups/ircDDBGateway/files/Beta/

## Binary for Linux


###debian/ubuntu apt
you may be required to install dependency's such as wx2.8 if so please see further down the page [debian dependency's](https://github.com/dl5di/OpenDV/wiki/ircDDB-Gateway#debian-jesse-and-ubuntu-1415)

    cd /tmp
    wget http://repo1.ham-digital.net/debian/dl5di.pk 
    sudo apt-key add dl5di.pk     
    cd ~
    sudo curl http://repo1.ham-digital.net/debian/opendv.list -o /etc/apt/sources.list.d/opendv.list
    ##alternative if it should not work:
    #sudo curl http://download.prgm.org/dl5di-soft/opendv/repositories/debian/opendv.list -  o/etc/apt/sources.list.d/opendv.list
    sudo apt-get update 
    sudo apt-get install ircddbgateway

Later updates will be installed as usual by the following or apt-get system updates

    sudo apt-get update
    sudo apt-get upgrade ircddbgateway 

In case of an issue you may easily step back to the version which was installed before:
    
    sudo apt-get downgrade ircddbgateway 

###fedora dnf

###centos yum
    
    curl http://repo1.ham-digital.net/centos5/opendv.repo -o /etc/yum.repos.d/opendv.repo
    yum clean expire-cache
    yum install rpmforge-release 
    yum clean expire-cache 
    yum install ircddbgateway 

Later updates will be installed as usual by

    yum update ircddbgateway 

In case of an issue you may easily step back to the version installed before:
    
    yum downgrade ircddbgateway 

If you are upgrading an IcomG2 gateway with the ircDDB-add-on installed from a yum package,
you need to enter the following command in addition:

    sed -i "s/enabled=1/enabled=0/g" /etc/yum.repos.d/ircddb.repo 


## Linux compile instructions

The instructions assume a fresh install and has packages for source code building the dev packages. Only the rPi has pre-built binary's at this time otherwise you get to build some code!

### debian-jesse and ubuntu 14/15

    sudo apt-get update 
    sudo apt-get upgrade 
    sudo apt-get install git build-essential libwxgtk3.0-dev portaudio19-dev libusb-1.0-0-dev chkconfig

legacy documentation wx2.8 dev

    cd /tmp
    wget http://ftp.debian.org/debian/pool/main/w/wxwidgets2.8/libwxgtk2.8-dev_2.8.12.1%2bdfsg2-2_amd64.deb
    wget http://ftp.debian.org/debian/pool/main/w/wxwidgets2.8/wx2.8-headers_2.8.12.1%2bdfsg2-2_amd64.deb
    wget http://ftp.debian.org/debian/pool/main/w/wxwidgets2.8/libwxgtk2.8-0_2.8.12.1%2bdfsg2-2_amd64.deb
    wget http://ftp.debian.org/debian/pool/main/w/wxwidgets2.8/libwxbase2.8-dev_2.8.12.1%2bdfsg2-2_amd64.deb
    wget http://ftp.debian.org/debian/pool/main/w/wxwidgets2.8/libwxbase2.8-0_2.8.12.1%2bdfsg2-2_amd64.deb
    wget http://ftp.debian.org/debian/pool/main/w/wxwidgets2.8/wx-common_2.8.12.1-12_amd64.deb
    wget http://ftp.debian.org/debian/pool/main/libj/libjpeg8/libjpeg8_8d1-2_amd64.deb
    sudo dpkg -i libjpeg8_8d1-2_amd64.deb
    sudo dpkg -i wx2.8-headers_2.8.12.1+dfsg2-2_amd64.deb
    sudo dpkg -i libwxbase2.8-0_2.8.12.1+dfsg2-2_amd64.deb
    sudo dpkg -i libwxbase2.8-dev_2.8.12.1+dfsg2-2_amd64.deb
    sudo dpkg -i wx-common_2.8.12.1-12_amd64.deb
    sudo dpkg -i libwxgtk2.8-0_2.8.12.1+dfsg2-2_amd64.deb
    sudo dpkg -i libwxgtk2.8-dev_2.8.12.1+dfsg2-2_amd64.deb
    sudo apt-get -f install

### centos 7

work in progress KRK
rpm -Uvh http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-5.noarch.rpm


    sudo yum install git gcc-c++ libusb-devel.x86_64

### fedora 23

    sudo dnf install gcc-c++ portaudio-devel.x86_64 libusb-devel.x86_64 wxGTK3-devel.x86_64

build fails because of a call to /usr/lib/rpm/redhat/ - needs investigation provided a silly work around for now

    mkdir /usr/lib/rpm/redhat/ && touch /usr/lib/rpm/redhat/redhat-hardened-ld

## raspberryPi

### install rPi Pre-reqs

    sudo apt-get update 
    sudo apt-get upgrade 
    sudo apt-get install build-essential libwxgtk3.0-dev portaudio19-dev libusb-1.0-0-dev chkconfig python-serial wiringPi

### Install pre-compiled Package to rPi
the following is to install a pre-compiled package that is tested typically these match the yahoo! group compiled binary. or use the dev code below.

    cd /tmp
    wget http://repo1.ham-digital.net/debian/dl5di.pk 
    sudo apt-key add dl5di.pk     
    cd ~
    sudo curl http://repo1.ham-digital.net/raspbian/opendv.list -o /etc/apt/sources.list.d/opendv.list
    sudo apt-get update 
    sudo apt-get upgrade
    sudo apt-get install ircddbgateway


## Development - Build Code from Source

To pull for the first time

    cd ~
    git clone https://github.com/dl5di/OpenDV.git

To update to latest code

    cd ~/OpenDV
    git pull

Compile

    cd ~/OpenDV/ircDDBGateway
    ## you may need a 'make clean' if upgrading to latest code from a previous compile
    make
    sudo make install