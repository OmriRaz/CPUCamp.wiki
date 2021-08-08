# **Program your design on your FPGA board**

Want to permanently program your board, so your design doesn't get erased after every power-off?

This tutorial explains the difference between `.sof` and `.pof` files, and how to permanently program your FPGA design on your development board.

***
### **`.pof` and `.sof` programming files**
There are two types of programming files for the boards we're using (Terasic DE10-Lite and µLab Kiwi):
* `.sof` file - Used to program a volatile configuration on the FPGA, which means the design has to be re-programmed after every power-off.
> The main benefit of programming the volatile configuration, is programming speed. The upload time is a lot shorter than programming the `.pof` file.
>
> You should use the volatile configuration memory for prototyping and development.

* `.pof` file - Used to program the flash memory of the FPGA, which means that the design will be retained after a power cycle.
> Programming the flash usually takes longer than uploading volatile configurations.
> 
> You should program the FPGA's flash only when you finish your project and want the FPGA to retain your design.


***
### **Programming your development board**
To program your FPGA, you need to compile your project.
The compilation will generate both the `.sof` and `.pof` files

In order to program your board, open the `Program Device` tab.
Once opened, you will need to select the programming file you want to flash to the FPGA.

To program your design permanently, choose the `.pof` file, and select `Program/Configure`:

![](https://github.com/OmriRaz/Kiwi-Project-Samples/blob/main/WikiData/Programming.png)

After you have selected the programming file (In this case `.pof`, because we want to permanently program the FPGA),

We need to connect the development board to the PC, in order to program it.

After connecting your board, you will need to select it in `Hardware Setup`.

The board should get recognized as `USB-Blaster`:

![](https://github.com/OmriRaz/Kiwi-Project-Samples/blob/main/WikiData/HardwareSetup.png)

Select the `USB-Blaster` device, close the pop-up `Hardware Setup` box, and click on `Start` in the `Programmer` box.

When finished, the board should be permanently programmed with your design, and retain it after a power cycle.

If the board loses the configuration after a power cycle, make sure you programmed the `.pof` file and not the `.sof` file.

