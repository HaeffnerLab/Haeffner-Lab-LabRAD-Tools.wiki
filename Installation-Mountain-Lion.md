We will be using MacPorts to install python and python libraries. This provides a working environment separate from the system python.

* Download and Install MacPorts from http://www.macports.org/

Then run the following commands in terminal

    sudo port selfupdate
    sudo port install python27
    sudo port select --set python python27

## Install pylabrad

### SVN Checkout

Gets the latest source code

    sudo port install py27-twisted
    cd ~/Downloads
    svn co https://pylabrad.svn.sourceforge.net/svnroot/pylabrad/trunk pylabrad
    cd pylabrad
    sudo python setup.py install

## Additional Packages

In addition to the basic pylabrad installation, the user may want to install scientific processing or graphical python libraries, or drivers. Keep in mind these have to be installed in the virtual environment.

### numpy
    sudo port install py27-numpy

### matplotlib ###

    sudo port install py27-matplotlib

### scipy

    sudo port install py27-scipy

### qutip

Follow instructions:
    http://code.google.com/p/qutip/
    
### pyserial
    pip install py27-serial

### PyQt 

    sudo port install py27-pyqt4