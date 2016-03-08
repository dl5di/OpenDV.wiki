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

    cd ~/OpenDV/AnalogueRepeater
    ./configure
    make
    sudo make install

###Compile  - DStarRepeater

    cd ~/OpenDV/DStarRepeater
    ./configure
    make
    sudo make install

###Compile  - DummyRepeater

    cd ~/OpenDV/DummyRepeater
    ./configure
    make
    sudo make install