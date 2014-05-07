# LabRAD Haeffner Lab

## Introduction

This wiki is for describing LabRAD clients and servers that are specific to our lab. Please refer to the [Collaborative LabRAD](https://github.com/LabRAD/LabRAD/wiki) for generally applicable instructions, tutorials, installation procedures, etc.

## Client Descriptions

Semahpore [Client](wiki/Semahpore-Client)

Drift Tracker Gui [Client](wiki/Drift-Tracker-Gui-Client)

Switch Control [Client](wiki/Switch-Control-Gui-Client)

DDS Control [Client](wiki/DDS-Control-Gui-Client)

## Server Descriptions

Node [Server](wiki/Node-Server)

Registry [Server](wiki/Registry-Server)

Serial [Server](wiki/Serial-Server)

APT Motor [Server](wiki/APT-Motor-Server)

Andor Server [Server](wiki/Andor-Camera-Server)

Pulser [Server](wiki/Pulser-Server)

Multiplexer [Server](wiki/Multiplexer-Server)

Data Vault [Server](wiki/Data-Vault-server)

**GPIB Servers** 

Framework:
* GPIB Bus [Server](wiki/GPIB-bus-server)
* GPIB Device Manager

Device Servers:
* Agilent 33220A
* Agilent E3633A
* Agilent N5747A
* Keithley 2100
* Keithley 2110
* Rigol DG4062
* Rohde&Schwarz SMB100A
* Tektronix TDS2014C
* Tektronix TDS1002B
* Thorlabs PM100A

## Additional Tips

* Ipython shell provides tab completion for LabRAD servers and server settings. On windows [pyreadline](https://pypi.python.org/pypi/pyreadline/2.0) package is additionally required.

## Installation

Install pylabrad on: [Kubuntu 12.04](wiki/Installation-pylabrad-Kubuntu-12.04)

Install pylabrad on: [Mac OS X 10.8 Mountain Lion](wiki/Installation-Mountain-Lion)

Install pylabrad on: [Windows 7](wiki/Installation-Windows-7)

Set up the [Environmental Variables](wiki/Environmental-Variables)

Additional installation of lab-specific [settings](wiki/Lab-Installation)

## Development with Git

[Git Instructions](wiki/Git-Instructions)

## List of projects

* Convert all GUIs to use the shared connection object
* Replace multiplexer configuration file with registry configuration
* Improved grapher