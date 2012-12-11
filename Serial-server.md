### Version Tracking ###

#### Version 1.1 ####

#### Version 1.2 ####

Changes to the original serial_server_v1_1 found among provided LabRAD [modules](http://sourceforge.net/projects/labradmodules/files/Hardware%20Interface%20Servers/Serial%20Ports/) include:

* support for both windows and linux
* additional settings for flushing input and output

### Troubleshooting

#### Ubuntu Ports Not Found

On Linux, if no serial ports are found, make sure the user has the right permissions to open the serial ports.

    ls -l /dev/

For instance, one can add the user to the group dialout

    adduser username dialout

To make sure one can open the port, use the python serial library, i.e

    import serial
    ser = serial.Serial('/dev/ttyUSB0')