Welcome to the XWare wiki!

# Requirements

### Installing Linux

XWare operates on a Linux environment. Guides to install Raspberry Pi OS (a flavor of Linux) are included here:

[[Linux on a Raspberry Pi|Installing-RPi-OS#raspberry-pi]]\
[[Linux on a Virtual Machine|Installing-RPi-OS#virtual-machine]]

To start using XWare, please first install the following packages to your clients:

### Gateway device requirements

The Gateway only requires the user to install the MQTT broker and client functionality:

[[MQTT for Linux|Installing-MQTT-on-Linux]]

### Server device requirements

The server needs both the MQTT functionality along with OM2M functionality, which itself requires Java. Since the server would conventionally be installed in either Linux or Windows, guides for both OS's are provided:

[[MQTT for Linux|Installing-MQTT-on-Linux]] ([[for Windows|Installing-MQTT-on-Windows]])\
Java 1.8<sup>1</sup> for Linux (for Windows) (under construction)\
OM2M installation for Linux (for Windows) (under construction)

<sup>1</sup> Note that Oracle Java 1.8 is required; OpenJDK or later versions of Java are unsupported.

# Tutorials

Deploying XWare Gateway (under construction)\
Deploying XWare Server (under construction)\
Troubleshooting (under construction)

