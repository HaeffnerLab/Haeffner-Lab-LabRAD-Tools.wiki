To print out some basic information about the installation, do:

    import labrad
    print labrad.__version__
    print labrad.__revision__
    print labrad.__date__

Note, this prints out the information about the changes of the \_\_init\_\_.py file. If some other file was updated, it would not be reflected in this information. If more detailed version tracking is required, one may edit 

    /labrad/__init__.py 

to reflect the latest version and revision from the **trunk**.