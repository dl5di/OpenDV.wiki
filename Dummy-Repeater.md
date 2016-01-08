In use, the entries in the UR, RPT1, and RPT2 controls are set to the same values as you would expect to program into a radio, the example above gives an idea of what is expected. The values set in the UR, RPT1, and RPT2 controls are stored by the program and are restored when the program is started again.
Incoming transmissions appear in the Current area, and also in the list at the bottom of the screen. If any text is received from the user then that will appear also. The Repeater section shows data sent out from the gateway to the repeater which would appear over the air under various circumstances.
To transmit, set the callsigns correctly, and press the Transmit button. This is a toggle button and so does not need to be pressed continuously whilst on air. It should be clicked again to go back to receive. When on transmit, a message saying “Transmit” appears with a red background on the GUI to remind you of your status, if hat message goes off while the transmit button has been pressed then that probably means that you have timed out (see later).

A log of actions and errors is to be found in the file DummyRepeater-YYYY-MM-DD.log where YYYY-MM-DD is the current date. This file is found in the users’ home directory, however it can be disabled by passing the –nolog command line option when the program is started.
The program is configured by choosing the Preferences option under the Edit menu entry at the top of the screen.
It is possible to control the transmit and receive functions of the Dummy Repeater from external interfaces, these are the same ones that are supported by the Analogue Repeater, albeit simplified. This is controlled by the Controller tab of the preferences detailed below.

The Callsign Tab
This is where your callsign should be entered, the Callsign includes both parts of your callsign, the eight character main part and the four character extension.

The Sound Card Tab
This tab is where the sound card that is used for the microphone and speaker is set up.



    DummyRepeater.exe [-nolog]
    dummyrepeater [-nolog]
