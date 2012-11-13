### Troubleshooting

#### Ubuntu Ports Not Recognized

On Linux, if no serial ports are recognized, make sure the user has the right permissions to open the serial ports.

    ls -l /dev/

For instance, one can add the user to the group dialout

    adduser username dialout

To make sure one can open the port, use the python serial library, i.e

    import serial
    ser = serial.Serial('/dev/ttyUSB0')

#### Ubuntu Ports Keep Changing

To display information about a given port use:

    udevadm info -q all -n /dev/ttyUSB0
    udevadm info --attribute-walk --path=/sys/bus/usb-serial/devices/ttyUSB
    
cd /etc/udev/rules.d/
udevadm test /dev/ttyUSB0
ATTR{serial}=="...", NAME='ttyUSB10"
