## **What's Quartus Prime?**



Quartus Prime is the IDE (Integrated Development Environment) we use to program and develop projects on the Kiwi. 
 
It includes a code editor, compiler (which takes the code we write and translates it to logic circuits,   
checks if there are any errors in the code, etc...), a programmer (to interface with the Kiwi through USB), and lots of helpful development tools to build and debug our projects.

***
## Installing Quartus Prime

In order to download the required files, go to the [Quartus Prime installation page](https://fpgasoftware.intel.com/?edition=lite).  
Make sure the latest version of Quartus Prime is selected, and select the `lite` edition.  
  
![](https://github.com/OmriRaz/Kiwi-Project-Samples/blob/main/WikiData/QuartusInatallationPage.png)

After you have finished downloading the Quartus setup file, start the installation and follow the directions in the installer.  
Now the Quartus Prime IDE is installed, but we still need to add the FPGA's device files.    
In order to do that, Select the MAX10 device family in the `devices` section, and download the file. 

![](https://github.com/OmriRaz/Kiwi-Project-Samples/blob/main/WikiData/Devices.png) 

The `.qdz` file contains the MAX10 device's settings and information required to develop projects on the MAX10 device family.  
To add it, open the `Device Installer` (Through the Windows search bar)  
Select the download folder of the `.qdz` file, and continue.
after selecting the directory of the file, you'll see a selection window for the components you want to be installed.
Select the MAX10 FPGA and continue.  
![](https://github.com/OmriRaz/Kiwi-Project-Samples/blob/main/WikiData/DeviceInstallation.png) 
 
After you have installed the MAX10 device family, you can open Quartus Prime, start programming, or download an existing project from this [Github repository](https://github.com/OmriRaz/Kiwi-Project-Samples). - `linked to Kiwi repo, will be changed to CPUCamp repo`.

 




