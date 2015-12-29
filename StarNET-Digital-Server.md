The ircDDB Gateway includes five STARnet Digital groups, however if a dedicated STARnet Digital server is required, which includes no support for repeater hardware or software, and allows up to fifteen groups, then this is the program to use.
On Windows the gateway program is named StarNetServer.exe and is a GUI based program, as is the Linux version which is named starnetserver. Also on Linux is a program named starnetserverd which is a command line version of the repeater.
The -daemon command line switch is used on the command line version to put the program into the background, and to disassociate it from the controlling terminal. The program will return immediately, but using the ps command will show that it is running in the background. 

The location of the configuration file, which is used when running under Linux is normally found in the /etc directory. The -confdir option allows the location of the configuration file’s directory to be set explicitly. This option is also available under Windows but is not used. A log of actions and errors is to be found in the file StarNetServer-YYYY-MM-DD.log where YYYYMM-DD is the current date. This file is normally found in the /var/log directory under Linux and the
users’ home directory under Windows, but this location may be overridden by the -logdir command line option. The log may be disabled by giving the -nolog option on the command line. Logging is still performed, but it goes to stderr and therefore may easily be ignored, or redirected to another target. A copy of the last twenty lines of the log is displayed in the GUI screen.


    StarNetServer.exe [-nolog] [-gui] [-logdir directory] [-confdir directory]
    starnetserver [-nolog] [-gui] [-logdir directory] [-confdir directory]
    starnetserverd [-daemon] [-nolog] [-logdir directory] [-confdir directory]