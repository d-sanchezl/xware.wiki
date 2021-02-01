Whether you want to write your own code for MQTT communication or if you wish to deploy XWare, Python and some specific libraries need to be installed. If you have already isntalled Python and the MQTT Python library, head to [the usage guide below](#using-mqtt-with.-python).

# Python on Linux

Python 3 comes installed by default on Raspberry Pi OS. To install the MQTT python library, you may use the following command in the terminal:

```
pip3 install paho-mqtt
```
For coding purposes, you may use the built-in 'Thonny' IDE (Integrated Development Environment) that is preinstalled in Raspberry Pi OS, althought any python-compatible IDE will work.

# Python on Windows

You must install python on Windows by downloading it from [the official website](https://www.python.org/downloads/windows/). Make sure to install Python 3.X, as the XWare code is not compatible with Python 2. If prompted during installation, add python to the PATH variable; if not prompted, manually add the python installation folder to PATH by [following this guide](https://stackoverflow.com/questions/44272416/how-to-add-a-folder-to-path-environment-variable-in-windows-10-with-screensho/44272417#44272417).

Verify that Python was correctly installed by typing ```python``` on a command window, making sure this starts a python session (noted by the ```>>>```):

<p align="center"> <img src="img/python-install.png" width="60%" heigth="60%"> </p>

To install the MQTT python library, you may use the following command in a (different) command prompt window:

```
pip3 install paho-mqtt
```

As for an IDE, you may also use a Windows version of [Thonny](https://thonny.org/), or you can use a more full-fledged IDE like [Spyder](https://github.com/spyder-ide/spyder), [Atom](https://atom.io/) or [Visual Studio Code](https://code.visualstudio.com/).

Regardless of which IDE you choose, you will have to configure it to use the Python you installed as the default interpreter. In the case of Thonny, open the program and click on Run -> Select interpreter... -> Alternative Python 3 interpreter. Then select ```python.exe``` in the Python installation directory.

<p align="center"> <img src="img/thonny-step1.png" width="55%" heigth="55%"> </p>
<p align="center"> <img src="img/thonny-step2.png" width="55%" heigth="55%"> </p>

# Using MQTT with Python

(under construcxtion)