## Install LabRAD Manager

* The manager file are found on [LabRAD](http://sourceforge.net/projects/labrad/) sourceforge.
* One may also want to install RegistryEdtior from LabRAD [Modules](http://sourceforge.net/projects/labradmodules/)

## Install pylabrad Requirements

* Install python 2.7 http://python.org/download/releases/2.7.3/
* Install Zope.Interface for Python 2.7: http://pypi.python.org/pypi/zope.interface/4.0.1 


Download the .tar.gz file, and then run 

    python setup.py install


* Install Twisted 12.2 for Python 2.7 from http://twistedmatrix.com/trac/. Use the 32bit installer.

## Install pylabrad

This can be done in two ways: using the binary file or installing from source:

### Binary

This is the easiest way but may not provide the latest bug-fixes. Download and install from http://sourceforge.net/projects/pylabrad/files/pylabrad/. You may need to run this installation file as administrator.

### SVN Checkout

Gets the latest source code

* Install tortoiseSVN from http://tortoisesvn.net/downloads.html . 

Then use the windows shell.

    cd Downloads
    svn co https://pylabrad.svn.sourceforge.net/svnroot/pylabrad/trunk pylabrad
    setup.py install

## Install Additional python modules:

* Install pyserial from http://pypi.python.org/pypi/pyserial . Note that pyserial 2.6 is used with python 2.7.
* Install numpy from http://sourceforge.net/projects/numpy/files/ (choose python2.7 version)
* Install matplotlib from http://sourceforge.net/projects/matplotlib/files/ (choose python2.7 version)
* Install PyQT for python 2.7 from http://www.riverbankcomputing.co.uk/software/pyqt/download
* Install scipy from http://sourceforge.net/projects/scipy/files/scipy/0.9.0/ 

## Direct Ethernet Server (if necessary)

* Install the winPcap library: http://www.winpcap.org/install/default.htm 
* Server found among LabRAD Modules LabRAD Modules: http://sourceforge.net/projects/labradmodules/

## Node Server

* Install pywin32 from sourceforge http://sourceforge.net/projects/pywin32/

## Install GPIB support

* Install NI VISA drivers from http://joule.ni.com/nidu/cds/view/p/id/2914/lang/en
* Install pyvisa from http://sourceforge.net/projects/pyvisa/. May need to run installation as an administrator 

### Opal Kelly (if necessary)

* Use the Opal Kelly CD to install the drivers, the 32bit version works well on 64bit Windows 7. 

## Troubleshooting:

* In case a msvcr71.dll is missing, download it http://www.dll-files.com/dllindex/dll-files.shtml?msvcr71 and put to /windows/system/