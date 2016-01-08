This is an analogue and D-Star (sound card, GMSK modem, DVAP, DV-RPTR modem, Dummy, and Split) repeater control unit that runs under Windows and Linux. The analogue repeater includes most of the features expected of a repeater logic unit. The analogue repeater is customisable to behave in a number of different ways, and to mimic existing repeater logic units. Further provision is made with the analogue controller to include an external input from a program such as EchoLink or IRLP, or even the Dummy Repeater.

In addition there is the DExtra Gateway, DCS Gateway, and Parrot Controller which are meant to operate with the repeaters to provide further facilities. The DExtra Gateway allows access to the DExtra reflectors and gateways, the DCS Gateway is similar to the DExtra Gateway but accesses the DCS reflectors instead, and the Parrot Controller can generate audio beacons or echo incoming transmissions after a selectable delay.

# Hardware
If you are using the sound card based repeaters you will need, as well as a PC, you'll also need a Velleman K8055 USB control board, or a URI USB combined audio card and ports, or a serial port, which handles all of the interfacing to the outside world, apart from the audio (except the URI USB). A serial port, real or virtual may also be used by the software to interface the analogue repeater to external programs or hardware. For the GMSK Repeater you will need a Satoshi compatible GMSK modem, for the DVAP Node you will need a DVAP, and for the DV-RPTR Repeater you will need a DV-RPTR modem.

---need table---

RF Squelch 1 and RF Squelch 2 are connected to a squelch output of the receiver, and are used to allow different squelch settings to be used for different access techniques. RF Squelch 1 is typically set to a lower threshold than RF Squelch 2 and represents the squelch used when receiving an input signal with the correct CTCSS frequency, RF Squelch 2 is used when accessing the repeater with carrier only and when starting the repeater up with a 1750 Hz tone and no CTCSS. In the absence of two squelch outputs, both should be connected together and switched as one. The software does its own audio muting so the radio does not need to control the audio itself unless it does already.

The External CTCSS Input is connected to an external hardware CTCSS decoder as provided on some receivers. The choice to use this, or the internal decoder along with RF Squelch 1 is determined by a setting within the GUI. 

The External Squelch is used with external programs such as EchoLink or IRLP and is switched to indicate that audio is being received from this second source.

Unlike the RF Squelch, there is only one, and it is not expected that the input audio from the external source will have either CTCSS or a toneburst attached.

This input is also available from an optional serial port pin. It is probable that both programs will be running on the same PC and the serial port in question will be a virtual null modem cable rather than real hardware.
An optional Battery Operation is provided so that the repeater can indicate to users that it is using batteries and therefore should be used sparingly. This is indicated by a change of the Ack as well as an entry on the status screen of the GUI.

The Disable input is used to set the repeaters in to Shutdown mode, and when released will restore it into Listening mode. This input can be used as either an external hardware shutdown facility. A more interesting use is to connect this input to an Active output of another repeater to allow for two repeaters (e.g. analogue and D-Star) to operate side by side. This would require two sets of audio cards and controller boards, as well as audio splitters/combiners.
The outputs include two which represent the internal status of the software and two for controlling "transmitters", real or virtual.

The two status outputs are Heartbeat and Active, Heartbeat toggles every one second when the software is running correctly and is an indication of the health of the software. A lack of toggling of this line indicates that the software has hung and is in need of restarting.

Active goes high when the repeater transmits and for a period afterwards, this period being set within the configuration programs. In the analogue repeater this line does not have the delay when only sending the beacon.
RF Transmit is to key the repeater transmitter, and is allied to the Squelch1 and Squelch2 input lines. External Transmitter is indicative that audio for transmission over the external system (EchoLink or IRLP for example), this output is also optionally available on the same serial port that as the External Squelch input.

The four remaining outputs, if supported, can be used to control external hardware, and are accessed from the GUI menu.

---table---

The meanings of the pins are identical to those used on the analogue repeater apart from only having one transmit output and no external battery input. See the definitions above for more information about the pins that are used. The GMSK Repeater and DV-RPTR Repeater also have the option to use a Velleman K8055 as an external controller in order to interface to an analogue repeater controller to form a dual-mode repeater, and to offer control options for hardware.

###The D-Star Repeaters
There is a lot of commonality between the different D-Star repeater implementations, with the main differences between them relating to the way that they interface to the radio. The D-Star Repeater uses a sound card, the DV-RPTR Repeater uses the DV-RPTR modem, the DVAP Node uses the DVAP, the GMSK Repeater uses a GMSK modem, and the Dummy Repeater uses the DV-Dongle but no radio interfacing hardware. The Split Repeater is also an oddity as it used to split the D-Star data between more than one transmitter and receiver, which can be used for a non co-sited transmitter and receiver for example with a 6m or 10m repeater, or to have multiple receivers and then the software will choose the receiver receiving the best signal.

In order to reduce the length of the document, the areas of commonality between these repeaters is presented here, and the repeater specific parts of the different D-Star repeaters is presented in the repeater specific sections below.
An area of commonality is the configuration, and the common configuration tabs are presented below.

# Configuration

##The Callsign Tab
Here you enter your chosen radio **Callsign** without the usual D-Star suffix. The suffix is one of A, B, or C with C for 2m, B for 70cms, and A for 23cms. Other bands like 6m, 4m, 220MHz, or 928MHz are more problematic. The program will append the two parts with the correct number of spaces. The Gateway callsign is also set here, typically it will be the same as the main callsign, but need not be, the G at the end of the callsign is appended automatically.

The **Mode** allows for the selection of “Simplex”, “Duplex”, “Gateway”, “RX Only”, “TX Only”, or “TX and RX”, with the default being Duplex. In Duplex mode the repeaters acts just like an Icom D-Star repeater and requires the use of seperate transmitters and receivers, as well as cavity filters, etc. In Simplex mode only one transceiver is required, and any valid input signal is transferred over to the network without being transmitted, and any input from the network is transmitted, no acks are generated in this mode. This allows for a simple D-Star point of presence to be established.
The Gateway mode allows the software to be used as a remote access to the D-Star network (with appropriate gateway software) to a standalone D-Star repeater. This mode uses either a simplex or duplex radio and appears as a normal user to the standalone repeater with network access. The callsigns being sent through the standalone repeater will appear a little different to using a fully connected D-Star repeater, but it will be very similar to use.

The remaining three modes are for use with the Split Repeater. In “RX Only” mode, the repeater only passes received data and will never transmit, conversely the “TX Only” mode is the opposite with the repeater only transmitting data and not receiving. The “TX and RX” mode is a combination of the “TX Only” and “RX Only” mode with the transmit and receive processing operating completely independently and the Split Repeater doing the main processing.

Note that this Mode setting is more restricted on the DVAP Node because it is a simplex only device and only runs 10mW on transmit, therefore neither the “Duplex”, “Gateway”, nor the “TX and RX” modes are available for that hardware.

The **Ack** setting is to make the repeater software send a short transmission after each transmission, this can be thought of as an acknowledgement. This is switchable via the Ack option. Typically this will be enabled in Simplex or Duplex mode, this makes no sense in Gateway mode and is disabled, and set to Disabled when the mode is set to anything other than Simplex or Duplex. The options are “Off”, “BER”, or “Status”, with Off disabling the ack altogether, BER setting the ack text to include the callsign of any linked systems and the bit error rate (BER) of the last transmission, and Status sets the ack test to be the full link status text in the appropriate language.

**Restrict** is used to limit the stations allowed to access the repeater to those whose first seven character of their callsign (my) is the same as the repeater. This restriction was added to allow for the creation of hot spots with limited third-party access, as required by the UK licence unless specially licenced. For example with Restrict set to Yes, and my repeater callsign was "G4KLX  C", I would be able to access with my callsign set to "G4KLX  x" where x may be any character. Attempts to access a restricted repeater are logged.

**RPT1 Validation** which is by default on, is used control access to the repeater based on RPT1. If it is on then only stations in duplex mode with the correct callsign set in the RPT1 position, this is standard behaviour for D-Star repeaters. If it is set to off then a D-Star radio in simplex mode can also access the repeater and the correct values will be inserted into RPT1 and RPT2 within the repeater software.

##The Network Tab
The Network tab is for entry of the **IP address**, not hostname, of the Gateway to the D-Star Reflector. This should be in standard dotted IP notation. Leaving the IP address as blank stops the Repeater from communicating with a Gateway. The port of the Gateway is set here and should be between 1 and 65535 with the default being 20010.

An entry for the **Local Address** is also available so that the repeater can be bound to a specific interface, real or virtual. Like the gateway address, this is in dotted IP address notation and not a hostname. Setting this entry to blank allows the repeater to bind to all network ports, the default. The local port can also be set, with the value being between 1 and 65535 and the default being 20011. It is not recommended that port numbers of 20001, 30001, 30051, or 40000 are used for either the Gateway or Local Port.

The values in this tab should match the values on the Gateway and Repeater tabs within the ircDDBGateway and on the Repeater tab of the DExtra or DCS Gateway and the Network Tab of the Parrot Controller.

##The Timers Tab
This controls the repeater timers, the **timeout**, and the period of time between a transmission ending and the ack being transmitted. The defaults for these are 180s and 500ms respectively, setting the timeout to zero removes the timeout. Changes to the configuration only take effect once the software has been restarted. Note that the timeout only affects radio users and not ones coming in from the network, it is expected that the remote systems will provide the required timeout.

The **ack timer** has a different use when in Gateway mode (see above), in that mode it is the time after the last transmission coming in via the network before the next transmission coming in via the network will be handled. This is to ensure that the repeater has time to send its ack, before the next one is transmitted.

The Timers Tab for the D-Star Repeater has one more entry than the Timers Tab in the other software and is covered in its own section below.

##The Beacon Tab
The beacon timer is used by the repeater to control the transmission of a repeater identification transmission when the repeater is not in use. The beacon may be silent with slow data **message** associated with it, or it may include audio which spells the callsign of the repeater as well as the slow data text.

The default beacon time is ten minutes, and setting it to zero suppresses the beacon. The text transmitted is set here, and by default is the name of the repeater software along with the version date, it is recommended that this text be replaced with something more meaningful, up to a maximum of twenty characters.

Setting the **Voice ** entry to On enables the beacon audio, and it is important that the **language** is also set correctly in this case so that the sound of the beacon is correct.

##The Control 1 and Control 2 Tabs
These are to allow remote control of the D-Star repeater using values of Your, RPT1 and RPT2 callsigns. The use of these commands is enabled or disabled at the top, and if enabled then values should be entered into the four fields. They do not need to be valid callsigns, and they will not be relayed through the repeater. The correct combination of RPT1, RPT2 and the Shutdown value in Your callsign will shutdown the repeater, while the correct combination of RPT1, RPT2 and the Startup value will restart it if it is shutdown.

The control entries for Status 1, Status 2, Status 3, Status 4, and Status 5 are used for triggering the status messages from the repeater. These messages are passed to the repeater from the ircDDB Gateway and are displayed on the screen, and the correct combination of Your, Rpt1, and Rpt2 will trigger a reply from the repeater with the status message in the slow data portion of the transmission.

The Output 1 to Output 4 commands flip the state of four output lines, if they are available.
Up to two external commands may be setup to run based on combinations of Your, RPT1, RPT2 callsigns. On the screen there are two entries each for Command 1 and Command 2, the first entry is the Your callsign used to invoke them, the second entry is the command itself. This text is sent to the shell and is outside the control of the repeater software, so be careful!

Note that configuration changes do not take effect until the software is re-started.
All commands are logged along with the My callsign, even for failed commands that have the correct RPT1 and RPT2 but not the correct values of Your callsign. It should be noted that the value used for RPT1 used here must be different from the callsign used for the repeater otherwise it will not correctly relay users.

##The Controller Tab
With the GMSK and DV-RPTR Repeaters, an optional controller may be specified so that the repeater may be interfaced to an analogue repeater controller, or to allow for the use of the controller to control local hardware.

The Type may only be a Velleman K8055, with the choice of up to one of four hardware addresses which are set on the Velleman PCB. The Time entry sets the hang time to be used on the active line. 

This will remain high for the pre-defined period after the repeater has stopped processing an incoming D-Star transmission, this includes timeouts and inputs with an invalid RPT1 setting.

---finish document

#Running the Repeater

The main screen simply shows the status of the repeater, and there are no controls to operate. You'll see a summary of any received stations, and a simple status panel to show what the repeater is doing.

Normally the GUI is disabled but it may be switched on in the Release build by specifying the -gui option on the command line, or by clicking on the View menu and enabling the GUI Updates.

The Status section shows the internal status of the repeater. The RX State shows the status of the receiver state machine, while the Rpt State shows the overall repeater state and it has a number of values including Listening, Waiting, Timeout, Valid and Invalid. An incoming D-Star transmission may not have the correct value in RPT1 or some other setting, and such a transmission would be received correctly but counted as Invalid and not relayed.
The TX value mirrors the transmit output pin on the modem.

The Headers section shows information about the currently received D-Star transmission, the callsigns in the header, and the header flags (in hex). This header is shown only if the header isn't corrupt but is shown even if it isn't valid from the point of view of the repeater.

The Timers section shows the state of the internal timers, all of their meanings have been discussed above, except for the watchdog. The values are displayed as n1/n2 where n1 is the current counting value and n2 is the trigger value, the values of n1 may go over n2 in operation. A value of zero for n1 indicates that the time is not active as will be seen.

It is possible to write .dvtool files of all the local RF D-Star traffic by enabling the Logging option on the File menu. This creates a .dvtool file for each incoming RF transmission, and can quickly fill up a disk unless care is taken to remove old .dvtool files.

