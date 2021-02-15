At the time of writing, the pre-compiled versions of OM2M available on the OM2M website do not include the MQTT plugin. We will compile OM2M ourselves, which requires both Apache Maven and Git.

1. First, download Apache Maven by entering their download page (https://maven.apache.org/download.cgi) and, under Files, downloading the "Binary zip archive". Use the link under the "Link" column:

<p align="center"> <img src="img/windows-maven-download.png" width="50%" heigth="50%"> </p>

2. Extract this zip file, and move the "apache-maven-X.Y.Z" folder to a directory of your liking. Now add " apache-maven-X.Y.Z **\bin** " folder to the PATH variable. For a guide on adding a directory to PATH as found in Stack Overflow, [click here](https://stackoverflow.com/a/44272417). If you move the location of the "apache-maven-X.Y.Z" folder, you will have to change the PATH variable.

3. Verify that Maven was installed properly by typing ```mvn -version``` in a command window.

<p align="center"> <img src="img/windows-maven-check.png" width="40%" heigth="40%"> </p>

4. Now, Install Git by going to their download page (https://git-scm.com/download/win) and downloading the installer for your Windows version (most likely, "64-bit Git for Windows Setup").

5. At one point, you will be asked to select components. Feel free to disable "Windows Explorer integration" if you do not wish to see Git options whenever you right-click a Windows folder:

<p align="center"> <img src="img/windows-git-components.png" width="40%" heigth="40%"> </p>

6. You will be asked to choose the default editor used by Git; if you use a dedicated text editor (such as Atom or Notepad++) select that. Otherwise, select Notepad:

<p align="center"> <img src="img/windows-git-notepad.png" width="40%" heigth="40%"> </p>

7. Continue the installation while leaving all other options in their default state. Verify that Git was installed properly by typing ```git --version``` in a command window. If this verification fails, try manually adding the "bin" subfolder in the git installation directory to PATH.

<p align="center"> <img src="img/windows-git-check.png" width="50%" heigth="50%"> </p>

8. Now we must clone the OM2M repository, which simply means to download the OM2M source by using git. In a command window, enter the command:

```git clone https://git.eclipse.org/r/om2m/org.eclipse.om2m```

* This will create a "org.eclipse.om2m" folder in the "default" Command Prompt location, which is usually C:\Users\\[username].

9. Enter the "org.eclipse.om2m" folder and go into the "org.eclipse.om2m.site.in-cse" subfolder, and open the “om2m.product” file. When asked what program to open with, select Notepad or any other text editor.

10. In this file, look for a line that reads:
```<plugin id="org.eclipse.om2m.binding.http"/>```

* And **add** this new line below it:
```<plugin id="org.eclipse.om2m.binding.mqtt"/>```

<p align="center"> <img src="img/windows-om2m-product1.png" width="40%" heigth="40%"> </p>

* Then look for a line that reads:
```<plugin id="org.eclipse.om2m.binding.http" autoStart="true" startLevel="2" />```

* And **add** this below:
```<plugin id="org.eclipse.om2m.binding.mqtt" autoStart="true" startLevel="2" />```

<p align="center"> <img src="img/windows-om2m-product2.png" width="50%" heigth="50%"> </p>

* In both cases make sure to keep the proper indentation. Save the file and and exit.

11. Finally, we must create a **new** Environment Variable and add the location of Java JDK. Enter the Environment Variables window, much as you would to add a variable to PATH; but instead of **editing** the PATH variable, you must **create** a new variable. More detailed instructions can be found [here](https://kb.wisc.edu/cae/page.php?id=24500), courtesy of the University of Wisconsin-Madison. Use these parameters:

Variable name: ```JAVA_HOME```\
Variable value: ```C:\Program Files\Java\jdk1.8.0_281```

* If you installed Java elsewhere, use this other install location; just make sure to point to the JDK folder and not the JRE folder.

12. Open a new command window and use cd to change to your _org.eclipse.om2m_ directory. For example:

```cd C:\Users\User\org.eclipse.om2m```

* Then, begin the compilation process by typing:

```mvn clean install -DskipTests=true```

* Note that this requires an internet connection, despite already having cloned/downloaded the OM2M source. After a few minutes, the compilation should complete:

<p align="center"> <img src="img/windows-om2m-success.png" width="50%" heigth="50%"> </p>

13. Create a new OM2M folder wherever you like; the final, usable installation of OM"M will eventually be here. For this tutorial, we will use ```C:\Users\User\OM2M```.

14. Go to ```C:\Users\User\org.eclipse.om2m\org.eclipse.om2m.site.in-cse\target\products\in-cse\win32\win32``` and copy the "x86_64" folder found there to your new OM2M folder. Once there, rename it to "in-cse".

15. Go to ```C:\Users\User\org.eclipse.om2m\org.eclipse.om2m.site.mn-cse\target\products\mn-cse\win32\win32``` and copy the "x86_64" folder found there to your new OM2M folder. Once there, rename it to "mn-cse".

* Note: these last "x86_64" folders in steps 14 and 15 might be named differently if you use Windows x32.

16. After these operations, you should have a folder tree that looks as this:

```
> OM2M
  > in-cse
    > configuration
    > configurations
    > p2
    > plugins
  > mn-cse
    > configuration
    > configurations
    > p2
    > plugins
```

17. Go to ```C:\Users\[username]\OM2M\in-cse\configuration``` and open the ```config.ini``` file. Add the following lines at the end:

```
# MQTT config
org.eclipse.om2m.mqtt.ip=localhost
org.eclipse.om2m.mqtt.port=1883
org.eclipse.om2m.mqtt.username=null
org.eclipse.om2m.mqtt.password=null
org.eclipse.om2m.mqtt.timeout=20
```

17. Perform the following checks to make sure everything was installed correctly:

A) Go to ```C:\Users\[username]\OM2M\in-cse\plugins``` and make sure the following file exists:

```org.eclipse.om2m.binding.mqtt_\[version number]```

B) Execute ```C:\Users\[username]\OM2M\in-cse\start.bat``` by double clicking it (this starts OM2M). Wait for it to start up and display ```osgi>``` as in the following image:

<p align="center"> <img src="img/windows-om2m-start.png" width="50%" heigth="50%"> </p>

* Now type ```ss mqtt```. You should get a confirmation that an MQTT plugin is running:

<p align="center"> <img src="img/windows-om2m-mqtt-check.png" width="50%" heigth="50%"> </p>

18. OM2M installation is complete. You may close any remaining command prompt windows.

# Verification

1. Open a new command window and start the MQTT server:

```mosquitto -c mosquitto.conf -v```

2. Start the OM2M server by executing the following file:

```C:\Users\[username]\OM2M\in-cse\start.bat```

3. (FINAL CHECK UNDER CONSTRUCTION)