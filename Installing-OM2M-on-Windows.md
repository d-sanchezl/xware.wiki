At the time of writing, the pre-compiled versions of OM2M available on the OM2M website do not include the MQTT plugin. We will compile OM2M ourselves, which require both Apache Maven and Git.

1. First, download Apache Maven by entering their download page (https://maven.apache.org/download.cgi) and, under Files, downloading the "Binary zip archive". Use the link under the "Link" column:

<p align="center"> <img src="img/windows-maven-download.png" width="50%" heigth="50%"> </p>

2. Extract this zip file, and move the "apache-maven-X.Y.Z" folder to a directory of your liking. Now add " apache-maven-X.Y.Z **\bin** " folder to the PATH variable. For a guide on adding a directory to PATH as found in Stack Overflow, [click here](https://stackoverflow.com/a/44272417). If you move the location of the "apache-maven-X.Y.Z" folder, you will have to change the PATH variable.

3. Verify that Maven was installed properly by typing ```mvn -version``` in a command window.

4. Now, Install Git by going to their download page (https://git-scm.com/download/win) and downloading the installer for your Windows version (most likely, "64-bit Git for Windows Setup").

5. At one point, you will be asked to select components. Feel free to disable "Windows Explorer integration" if you do not wish to see Git options whenever you right-click a Windows folder:

<p align="center"> <img src="img/windows-git-components.png" width="40%" heigth="40%"> </p>

6. You will be asked to choose the default editor used by Git; if you use a dedicated text editor (such as Atom or Notepad++) select that. Otherwise, select Notepad:

<p align="center"> <img src="img/windows-git-notepad.png" width="40%" heigth="40%"> </p>

7. Continue the installation while leaving all other options in their default state. Verify that Maven was installed properly by typing ```git --version``` in a command window.

8. Now we must clone the OM2M repository, which simply means to download the OM2M source by using git. In a command window, enter the command:

```git clone https://git.eclipse.org/r/om2m/org.eclipse.om2m```

* This will create a "org.eclipse.om2m" folder in the "default" Command Prompt location, which is usually "C:\Users\[username]".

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

<p align="center"> <img src="img/windows-om2m-product2.png" width="40%" heigth="40%"> </p>

* In both cases make sure to keep the proper indentation. Save the file and and exit.



