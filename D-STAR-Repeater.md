

# Configuration
The configuration of the D-Star Repeater is done either via the D-Star Repeater Configuration program, or via a text based script. 

The command lines to invoke the configuration program are:

Windows:

    DStarRepeaterConfig.exe [-confdir directory] [config name]

Linux:

    dstarrepeaterconfig [-confdir directory] [config name]


Under Windows the configuration is read and written to the registry under “HKCU\Software\G4KLX\D-Star Repeater”, it will also write the configuration out in a file in exactly the same format as would be used under Linux, this file may be copied over to Linux and used. The configuration directory under Windows is defaulted to the users home directory, and the file name used is the same as used under Linux. Under Linux the default configuration directory is set at build time and depends on the standards of the Linux distribution in use typically this is '/home/opendv/dstarrepeater' or 'etc'

For a simple basic configuration of one gateway and one repeater, only the Callsign and Modem tabs (as well as the modem details) need to be filled in. This will not allow the full set of features to be used, but would allow for a basic functioning system.

The “config name” is an optional name that is used to identify the particular instance of the repeater being configured, the name may be almost anything, however it is recommended to use a single number or letter. If only one repeater is needed then the “config name” can be omitted. This would be used to run multiple repeater systems on one PC system.

## Callsign Tab

The **CallSign Setting** you enter your chosen radio Callsign without the usual D-Star suffix. The suffix is one of A, B, or C with C for 2m, B for 70cms, and A for 23cms. Other bands like 6m, 4m, 220MHz, or 928MHz are more problematic. The program will append the two parts with the correct number of spaces. The Gateway callsign is also set here, typically it will be the same as the main callsign, but need not be, the G at the end of the callsign is appended automatically.

The **Mode Setting** allows for the selection of “Simplex”, “Duplex”, “Gateway”, “RX Only”, “TX Only”, or “TX and RX”, with the default being Duplex. In Duplex mode the repeaters acts just like an Icom D-Star repeater and requires the use of separate transmitters and receivers, as well as cavity filters, etc. In Simplex mode only one transceiver is required, and any valid input signal is transferred over to the network without being transmitted, and any input from the network is transmitted, no acks are generated in this mode. This allows for a simple D-Star point of presence to be established.

The remaining three modes are only for use with another copy of the D-Star Repeater operating in Split mode. In “RX Only” mode, the repeater only passes received data and will never transmit, conversely the “TX Only” mode is the opposite with the repeater only transmitting data and not receiving. The “TX and RX” mode is a combination of the “TX Only” and “RX Only” mode with the transmit and receive processing operating completely independently and the Split Repeater doing the main processing.

**The Gateway** setting allows the software to be used as a remote access to the D-Star network (with appropriate gateway software ircDDBGateway for example) to a standalone D-Star repeater. This mode uses either a simplex or duplex radio and appears as a normal user to the standalone repeater with network access. The callsigns being sent through the standalone repeater will appear a little different to using a fully connected D-Star repeater, but it will be very similar to use.

Note that this Mode setting is more restricted when using a DVAP, because it is a simplex only device and only runs 10mW on transmit. If “Duplex” is entered then it will be changed to “Simplex” internally and logged, if “TX and RX” mode is entered it will be changed to “RX Only” internally and logged.

The **Ack setting** is to make the repeater software send a short transmission after each transmission, this can be thought of as an acknowledgement. This is switchable via the Ack option. Typically this will be enabled in Simplex or Duplex mode, this makes no sense in Gateway mode and is disabled, and set to Disabled when the mode is set to anything other than Simplex or Duplex. The options are “Off”, “BER”, or “Status”, with Off disabling the ack altogether, BER setting the ack text to include the callsign of any linked systems and the bit error rate (BER) of the last transmission, and Status sets the ack test to be the full link status text in the appropriate language.

**Restrict Setting** is used to limit the stations allowed to access the repeater to those whose first seven character of their callsign (my) is the same as the repeater. This restriction was added to allow for the creation of hot spots with limited third-party access, as required by the UK licence unless specially licenced. For example with Restrict set to Yes, and my repeater callsign was "G4KLX  C", I would be able to access with my callsign set to "G4KLX  x" where x may be any character. Attempts to access a restricted repeater are logged.

**RPT1 Validation** which is by default on, is used control access to the repeater based on RPT1. If it is on then only stations in duplex mode with the correct callsign set in the RPT1 position, this is standard behaviour for D-Star repeaters. If it is set to off then a D-Star radio in simplex mode can also access the repeater and the correct values will be inserted into RPT1 and RPT2 within the repeater software.

**DTMF Blanking** can be set to On or Off, the default being On. In this case any D-Star DTMF tones are filtered out and will not be heard by users of the repeater regardless of the source of these tones. When set to Off no filtering takes place. The reason for this choice is for when a D-Star Repeater is being used on a remote hilltop without Internet access and a gateway, and is using a remote D-Star Repeater in Gateway mode, letting the DTMF tones through is needed to allow DTMF control of reflector linking or of CCS, otherwise the tones would not be received at the remote repeater.

**Error Reply** can be set to On or Off with the default being set to On. When On the repeater will, if receiving an invalid D-Star transmission, reply to it with a special acknowledgement transmission which may be used by the D-Star radio to reprogram its RPT1 and RPT2 values in order to use the repeater next time the user transmits. In cases where there is a large overlap of coverage of two repeaters then this acknowledgement can stop being useful and become annoying as users of the other repeater may receive these special transmissions when using the other repeater. In such cases setting it to Off is advised.

## The Network Tab
The Network tab is for entry of the **IP address**, not hostname, of the Gateway to the D-Star Reflector. This should be in standard dotted IP notation. Leaving the IP address as blank stops the Repeater from communicating with a Gateway. The port of the Gateway is set here and should be between 1 and 65535 with the default being 20010.

An entry for the **Local Address** is also available so that the repeater can be bound to a specific interface, real or virtual. Like the gateway address, this is in dotted IP address notation and not a hostname. Setting this entry to blank allows the repeater to bind to all network ports, the default. The **local port** can also be set, with the value being between 1 and 65535 and the default being 20011. It is not recommended that port numbers of 20001-20009, 30001-30009, 30051-30060, or 40000-40009 are used for either the Gateway or Local Port.

The values in this tab should match the values on the Gateway and Repeater tabs within the ircDDBGateway.
When the repeater is being used in “RX Only”, “TX Only” or “TX and RX” modes, the Name should also be entered. This should be a unique name for this repeater and is entered into the Split configuration screen of the repeater in Split mode. The details of this are beyond this document, but may be found in the “Setting Up the Split Mode” document. In all other modes, this entry may be left blank.

## The Timers Tab
This controls the repeater timers, the timeout, and the period of time between a transmission ending and the ack being transmitted. The defaults for these are 180s and 500ms respectively, setting the timeout to zero removes the timeout. Note that the timeout only affects radio users and not ones coming in from the network, it is expected that the remote systems will provide the required timeout.

The ack timer has a different use when in Gateway mode (see above), in that mode it is the time after the last transmission coming in via the network before the next transmission coming in via the network will be handled. This is to ensure that the repeater has time to send its ack, before the next one is transmitted.

## The Announcement Tab
The Announcements tab may be used to allow for the recording of messages over the air and then the controlled repeating and deleting of those messages. If enabled, the values of Record RPT1 and Record RPT2 should be set in the radio and when received by the repeater the audio is stored in a file. These values should be completely different from those used for accessing the repeater. The transmission while being recorded will not be repeated. Recording a new message automatically deletes an old message.

The Delete RPT1 and Delete RPT2 delete this recorded file. Again, these values should be completely different from those used by the repeater under normal circumstances.

Once a file is recorded, it is repeated by the repeater Time in minutes, unless the repeater is busy of course.
The recorded audio is in a file in your home directory named "Announce GB7XYZ B.dvtool" on Windows and "Announce_GB7XYZ_B.dvtool" on Linux. This file is read new each time the announcement is transmitted so can be replaced/uploaded to the computer behind the scenes if needed.

 If no file named "Announce_GB7XYZ_B.dvtool" is found then it will look for a file named "Announce.dvtool" in your home directory, so that a global announcement can be sent from all repeaters, but can be overridden by a locally produced dvtool file. At the end of your transmission to the repeater to record or delete your file, the repeater will helpfully reset your RPT1 and RPT2 values for you.

## The Beacon Tab
The beacon timer is used by the repeater to control the transmission of a repeater identification transmission when the repeater is not in use. The beacon may be silent with slow data text associated with it, or it may include audio which spells the callsign of the repeater as well as the slow data text.

The default beacon time is ten minutes, and setting it to zero suppresses the beacon. The text transmitted is set here, and by default is the name of the repeater software along with the version date, it is recommended that this text be replaced with something more meaningful, up to a maximum of twenty characters.

Setting the Voice entry to On enables the beacon audio, and it is important that the language is also set correctly in this case so that the sound of the beacon is correct.

## The Modem Tab
The need to support so many different types of hardware means that the modem tab is only used for choosing the particular hardware type in use. The real work is done after the Configure… button is pressed, and the hardware specific dialogue box appears. The hardware types supported are: DVAP, DVMEGA, DV-RPTR V1, DV-RPTR V2, DV-RPTR V3, GMSK Modem, Sound Card, and Split. The Split is not a hardware type, but is treated as such by the repeater.

## DVAP Tab specific settings
This allows for the settings on the DVAP to be set. The first entry is the Port which is the virtual serial port used by the DVAP. DVAPs come in either 2m or 70cms flavours and in order to ensure that no mistakes are made when entering the frequency, the type of DVAP needs to be selected, dependent on this setting, the range of frequencies that may be entered changes. The next entry is the Frequency, which is the transmit and receiver frequency in Hertz.
Next is the transmit power in dBm which ranges from -12 dBm (0.06 mW) to +10 dBm (10 mW), the default is the full +10 dBm. Finally is the squelch level which may be in the range from -128 dBm to -45 dBm, with the default being -100 dBm.

KRK EDIT PAGE 10


http://dsyncg2.dstarusers.org/info/