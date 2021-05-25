### Got your first FPGA board and want to start programming it?  
This tutorial shows how to open and compile your first project (note - this tutorial is based on pre-written project files)  
First of all, you'll need to download the Quartus archive file for your board, which contains the verilog, project, and pin assignment files.    
Download the `.qar` file from this [repository](https://github.com/OmriRaz/CPUCamp/tree/main/Samples/Blink/HDL), and select the appropriate file for your board.  

Once you have downloaded the file, open Quartus Prime.  
Under the `File` tab, open the `Open` tab, select the `quartus prime archive files` file setting in the file explorer, and select the `.qar` file you have downloaded.

![](https://github.com/OmriRaz/Kiwi-Project-Samples/blob/main/WikiData/RestoreArchivedProject.png)

After pressing OK, the project files will be extracted to the selected directory, and the project will open automatically in Quartus.  
In the left section of Quartus prime, you'll see the `Project Navigator`. It shows all of the files in the project.
Once you open the main verilog file (by double clicking it in the project navigator), the code will appear in the middle section of Quartus.

![](https://github.com/OmriRaz/Kiwi-Project-Samples/blob/main/WikiData/QuartusMainWindow.png)

The code you see in the main window is the Blink sample code, which is already documented and tested.  
To compile your project, click the `Compile` button, in the Tasks section (Lower left section of Quartus).
After compiling, any errors will show up in the messages section (which is located in the lowest part of Quartus).

To program your board, check `(Insert programming tutorial here)`
