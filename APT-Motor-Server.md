### Overview

The APT Motor Server interfaces with **Thorlabs TDC001** motorized translation stage controller box (translation stage serial numbers begin with '8'). The server uses the driver's dll library to communicate with the controller box and only works on Windows. It allows to perform basic functions such as movement and retrieving information from the translation stages.

### Setting Up

Simply modify the provided ``APT_config.py.example`` to provide names of serial numbers of the translation stages.

### Client

The server is designed to handle multiple stages (as defined in 'deviceDict') by accessing them each separately in a different LabRAD context. Server functions can be explored in APTMotorServer.py (the functions decorated with @setting). As an example, we will try to address the two stages in the above section by retrieving their serial numbers and moving them to different positions. **Note: The device takes units of millimeters.** 


    import labrad
    cxn = labrad.connect()
    server = cxn.apt_motor_server
    # find available devices
    availableDevices = server.get_available_devices()
    # we know that there are only two devices (though we could loop through all of them)
    LRcontext = cxn.context() # assign a unique context to the Left-Right stage
    server.select_device(availableDevices[i], context = LRcontext) # select the device
    UDcontext = cxn.context() # assign a unique context to the Up-Down stage
    server.select_device(availableDevices[i], context = UDcontext) # select the device
    # now we can address the devices
    print server.get_serial_number(context = LRcontext) # get serial number of Left-Right stage
    print server.get_serial_number(context = UDcontext) # get serial number of Up-Down stage
    server.move_relative(.001, context = LRcontext) # move the Left-Right stage by 1 micron.
    server.move_absolute(1.00, context = UDcontext) # move the Up-Down stage to the 1.000mm position

The limits of the stage are 6.5mm in each direction!

For a more complicated and thorough client, check out APTMotorClient.py.

### To Do

* Improve unit handling by requiring LabRAD units.
* Is it possible to get the limits directly from the hardware?

### Version Tracking

#### Version 1.1

* Separate configuration file (thanks Soenke)
* Improved stopServer method in case of identification error
* Simplified settings and improved comments





