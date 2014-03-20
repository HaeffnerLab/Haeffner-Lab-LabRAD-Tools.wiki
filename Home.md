# LabRAD Guide

## Introduction

[LabRAD](http://en.wikipedia.org/wiki/LabRAD) is an open source experimental control software developed by John Martinis [group](http://web.physics.ucsb.edu/~martinisgroup/software.shtml) at UCSB.  It was designed to be modular in order to scale well to deal with the complexity of modern quantum computing experiments. The software is broadly applicable beyond quantum computing efforts and is compatible with all major operating systems. You can read more about the LabRAD in the developer's [introduction](http://sourceforge.net/apps/trac/labrad/wiki) and a [thesis](http://web.physics.ucsb.edu/~martinisgroup/theses/Ansmann2009.pdf) describing the ideas. The developer's code in maintained in separate repositories for [LabRAD manager](http://sourceforge.net/projects/labrad/?source=directory), [pylabrad sourceforge](http://sourceforge.net/projects/pylabrad/?source=recommended) along with a [guide](http://sourceforge.net/apps/trac/pylabrad/) for writing servers and clients in python, [pylabrad git](https://github.com/maffoo/pylabrad), [LabRAD Modules](http://sourceforge.net/projects/labradmodules/?source=recommended) and [LabRAD for Delphi](http://sourceforge.net/projects/labrad4delphi/?source=recommended).

## Quick Start

* Follow the installation [instructions](wiki/#installation) below.

* Check the installed [Version](wiki/Check-Version)

* Start using [node](wiki/Node-Server) server to launch other servers 

## Tutorial

How to use [Units](wiki/Units-in-LabRAD)

How to use [Signals](wiki/Signals-in-LabRAD)

Advanced Twisted [Concepts](wiki/Advanced-Twisted)

Learn more about the LabRAD [Manager](wiki/Labrad manager)

Writing GUI Clients [Guidelines](wiki/Writing-Gui-Clients-Guidelines)

Writing LabRAD Servers [Basic](wiki/Writing-LabRAD-Servers-(Basic\))

##Topics:

* better introduction in one place
* @setting, description for variables, upper/lower case
* @inlinecallbacks
* yield
* context
* how to write pulse sequences
* how to write experiments
* multi-computer setup
* list of other groups using LabRAD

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