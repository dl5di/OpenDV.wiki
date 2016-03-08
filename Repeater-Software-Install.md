## Source Code - Build Code from Source

To pull for the first time

    cd ~
    git clone https://github.com/dl5di/OpenDV.git

To update to latest code

    cd ~/OpenDV
    git pull

*note you may need a 'make clean' if upgrading to latest code from a previous compile
You also want to check out the [ircddbgateway install page](https://github.com/dl5di/OpenDV/wiki/ircDDB-Gateway-Installation#linux-compile-instructions) and make sure you have installed all the required includes/development files.

###Compile  - AnalogueRepeater

Change Options if needed rpi example shown only

    cp settings_raspbian_armhf_pi2.mk settings.mk

or

    cp settings_raspbian_armhf_pi.mk settings.mk

    cd ~/OpenDV/AnalogueRepeater
    make
    sudo make install

###Compile  - DStarRepeater

    cd ~/OpenDV/DStarRepeater
    ./configure
    make
    sudo make install

###Compile  - DummyRepeater

Change Options if needed rpi example shown only

    cp settings_raspbian_armhf_pi2.mk settings.mk

or

    cp settings_raspbian_armhf_pi.mk settings.mk

    cd ~/OpenDV/DummyRepeater
    make
    sudo make install