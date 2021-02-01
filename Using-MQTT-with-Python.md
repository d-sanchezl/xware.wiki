Whether you want to write your own code for MQTT communication or if you wish to deploy XWare, Python and some specific libraries need to be installed.

# Python on Linux

Python 3 comes installed by default on Raspberry Pi OS. To install the MQTT python library, you may use the following command in the terminal:

```
pip3 install paho-mqtt
```

# Python on Windows

You must install python on Windows by downloading it from [the official website](https://www.python.org/downloads/windows/). Make sure to install Python 3.X, as the XWare code is not compatible with Python 2. If prompted during installation, add python to the PATH variable; if not prompted, manually add the python installation folder to PATH by [following this guide](https://stackoverflow.com/questions/44272416/how-to-add-a-folder-to-path-environment-variable-in-windows-10-with-screensho/44272417#44272417).

Verify that Python was correctly installed by typing ```python``` on a command window, making sure this starts a python session (noted by the ```>>>```):

<p align="center"> <img src="img/python-install.png" width="50%" heigth="50%"> </p>
