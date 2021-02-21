Whether you want to write your own code for MQTT communication or if you wish to deploy XWare, Python and some specific libraries need to be installed. If you have already installed Python and the MQTT Python library, head to [the usage guide below](#using-mqtt-with-python).

# Python on Linux

Python 3 comes installed by default on Raspberry Pi OS. To install the MQTT python library, you may use the following command in the terminal:

```
pip3 install paho-mqtt
```
For coding purposes, you may use the built-in 'Thonny' IDE (Integrated Development Environment) that is pre-installed in Raspberry Pi OS, although any python-compatible IDE will work.

# Python on Windows

You must install python on Windows by downloading it from [the official website](https://www.python.org/downloads/windows/). Make sure to install Python 3.X, as the XWare code is not compatible with Python 2. If prompted during installation, add python to the PATH variable; if not prompted, manually add the python installation folder to PATH by [following this guide](https://stackoverflow.com/questions/44272416/how-to-add-a-folder-to-path-environment-variable-in-windows-10-with-screensho/44272417#44272417).

Verify that Python was correctly installed by typing ```python``` on a command window, making sure this starts a python session (noted by the ```>>>```):

<p align="center"> <img src="img/python-install.png" width="70%" heigth="70%"> </p>

To install the MQTT python library, you may use the following command in a (different) command prompt window:

```
pip3 install paho-mqtt
```

As for an IDE, you may also use a Windows version of [Thonny](https://thonny.org/), or you can use a more full-fledged IDE like [Spyder](https://github.com/spyder-ide/spyder), [Atom](https://atom.io/) or [Visual Studio Code](https://code.visualstudio.com/).

Regardless of which IDE you choose, you will have to configure it to use the Python you installed as the default interpreter. In the case of Thonny, open the program and click on Run -> Select interpreter... -> Alternative Python 3 interpreter. Then select ```python.exe``` in the Python installation directory.

<p align="center"> <img src="img/thonny-step1.png" width="55%" heigth="55%"> </p>
<p align="center"> <img src="img/thonny-step2.png" width="55%" heigth="55%"> </p>


# Using MQTT with Python

The following is only compulsory if you plan on writing your own code, but it might be a good exercise even if you only intend to deploy XWare without making any modifications to it. Note that the following example code was made based on [this resource](http://www.steves-internet-guide.com/publishing-messages-mqtt-client/).

## Making a subscriber client

The following code creates a client and subscribes it to a given topic, using Python:

```python
# Import MQTT library
import paho.mqtt.client as mqtt

# Define topic to subscribe to
mqttTopic = 'PythonTest'

# Define IP address
ipAddress = 'localhost'

# Actions to perform when the client connects to the server
def on_connect(client, userdata, flags, rc):
    # Store the topic to connect to in the userdata variable
    print('Client is now connected!')
    client.subscribe(userdata)
    
# Actions to perform qhen a message is received
def on_message(client, userdata, msg):
    print('A new message is here!')
    print('Message: ' + str(msg.payload, 'utf-8'))

# Start the client with a predefined topic
client = mqtt.Client(userdata = mqttTopic)

# Assign the 'on_connect' and 'on_message' actions to the client
client.on_connect = on_connect
client.on_message = on_message

# Connect to the server and subscribe
client.connect(ipAddress)
client.loop_forever()
```

You can test it by copying it into Thonny and running it, then publishing a message to the specified topic using the terminal/command prompt method:

```
mosquitto_pub -h localhost -t "PythonTest" -m "This message is a python test"
```
<p align="center"> <img src="img/thonny-sub.png" width="40%" heigth="40%"> </p>

Note how this subscriber client keeps running permanently thanks to the ```client.loop_forever()``` line, unlike the following publisher client which sends a message and then terminates.

## Making a publisher client

The following code creates a client and publishes a message to a given topic, using Python:

```python
# Import MQTT library
import paho.mqtt.client as mqtt

# Define topic to subscribe to
mqttTopic = 'PythonTest'

# Define IP address
ipAddress = 'localhost'

# Actions to perform when the client publishes a message
def on_publish(client, userdata, result):
    # Store the topic to connect to in the userdata variable
    print('A message was published!')

# Start the client with a predefined topic
client = mqtt.Client(userdata = mqttTopic)

# Assign the 'on_publish' action to the client
client.on_publish = on_publish

# Connect to the server
client.connect(ipAddress)

# Pub a message
message = 'This message was sent from python!'
client.publish(mqttTopic,message)
```

You can test it by subscribing to the "PythonTest" topic in a command window using the following command line code, then copying the previous code into Thonny and running it:

```
mosquitto_sub -h localhost -t "PythonTest"
```
<p align="center"> <img src="img/thonny-pub.png" width="60%" heigth="60%"> </p>

Note how this publisher client does not include the ```client.loop_forever()``` line, meaning that it terminates as soon as it sends a message. If the client must send multiple messages in a cycle before terminating, a structure such as a ```for``` or a ```while``` would be needed.

## Python for both Pub and Sub

Now that the publisher and subscriber codes have been tested separately, you may run both to test a python-only use case of MQTT. To do this, run each of these scripts in a different machine and ensure that the message published by one is received by the other.

If you do not require the full MQTT+OM2M functionality, but would instead prefer to create your own MQTT python code, you may stop here. The following tutorials (as per the order in the wiki Home) are focused on XWare-specific requirements and deployment.