## Source Code - Build Code from Source

To pull for the first time

    cd ~
    git clone https://github.com/dl5di/OpenDV.git

To update to latest code

    cd ~/OpenDV
    git pull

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


    ## you may need a 'make clean' if upgrading to latest code from a previous compile