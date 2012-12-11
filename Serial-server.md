### Troubleshooting

#### Ubuntu Ports Not Found

On Linux, if no serial ports are found, make sure the user has the right permissions to open the serial ports.

    ls -l /dev/

For instance, one can add the user to the group dialout

    adduser username dialout

To make sure one can open the port, use the python serial library, i.e

    import serial
    ser = serial.Serial('/dev/ttyUSB0')
