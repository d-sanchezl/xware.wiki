At the time of writing, the pre-compiled versions of OM2M available on the OM2M website do not include the MQTT plugin. We will compile OM2M ourselves, which require both Apache Maven and Git.

1. First, download Apache Maven by entering their download page (https://maven.apache.org/download.cgi) and, under Files, downloading the "Binary zip archive". Use the link under the "Link" column:

<p align="center"> <img src="img/windows-maven-download.png" width="50%" heigth="50%"> </p>

2. Extract this zip file, and move the "apache-maven-X.Y.Z" folder to a directory of your liking. Now add " apache-maven-X.Y.Z **\bin** " folder to the PATH variable. For a guide on adding a directory to PATH as found in Stack Overflow, [click here](https://stackoverflow.com/a/44272417). If you move the location of the "apache-maven-X.Y.Z" folder, you will have to change the PATH variable.

3. Verify that Maven was installed properly by typing mvn -version.

4. Now, Install Git by going to their download page (https://git-scm.com/download/win) and downloading the installer for your Windows version (most likely, "64-bit Git for Windows Setup").

5. At one point, you will be asked to select components. Feel free to disable "Windows Explorer integration" if you do not wish to see Git options whenever you right-click a Windows folder:

<p align="center"> <img src="img/windows-git-components.png" width="40%" heigth="40%"> </p>

6. You will be asked to choose the default editor used by Git; if you use a dedicated text editor (such as Atom or Notepad++) select that. Otherwise, select Notepad:

<p align="center"> <img src="img/windows-git-notepad.png" width="40%" heigth="40%"> </p>

7. Continue the installation while leaving all other options in their default state.