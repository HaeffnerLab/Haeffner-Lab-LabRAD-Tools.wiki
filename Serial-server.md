### Version Tracking ###

#### Version 1.2 ####

Changed the original serial_server_v1_1 found among provided LabRAD [modules](http://sourceforge.net/projects/labradmodules/files/Hardware%20Interface%20Servers/Serial%20Ports/) 

* support for both windows and linux
* additional settings for flushing input and output

### Troubleshooting

#### Port Names Keep Changing

Devices may get assigned a new port name (COM1 instead of COM0 or ttyUSB1 instead of ttyUSBO) if they are restarted while the port is open. This is the case when the serial server and the device server are both running. To avoid this issue, the device server has to be turned off before power cycling or disconnecting the device.

#### Ubuntu Ports Not Found

On Linux, if no serial ports are found, make sure the user has the right permissions to open the serial ports.

    ls -l /dev/

For instance, one can add the user to the group dialout

    adduser username dialout

To make sure one can open the port, use the python serial library, i.e

    import serial
    ser = serial.Serial('/dev/ttyUSB0')