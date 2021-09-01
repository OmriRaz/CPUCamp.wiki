## Installing the USB Blaster drivers
***
Having trouble with programming your FPGA?
In some cases, the board might not be recognized under the `Select Device` section in the `Programmer` window.
The main cause for that is drivers that weren't installed correctly (for the Kiwi and the DE10-Lite), due to Windows updates (most of the time).

To solve that issue, you'll need to manually install the drivers through the device manager.

To install the drivers:
1. Plug your board into your PC.
2. Open `Device Manager`.
3. Make sure that the board shows up as `USB-Blaster` under `Other Devices`.
If your board doesn't show up, check your cables and try another USB port on your PC.
4. Right click on the `USB-Blaster` device, and select `Update Driver`.
5. Select `Browse my computer for drivers`.
6. Go to your Quartus Prime installation directory and select the `Drivers` folder. (IntelFPGA_Lite > 17.1 > Quartus > Drivers)
Don't go deeper within the `Drivers` folder.
7. After selecting the `Drivers` folder, click next until you're done*.
8. Go back to the `Programmer` Window in Quartus prime, select `Hardware Setup` and select your board.
If your board doesn't show up, make sure that your drivers were installed properly, check your cables and try other USB ports.

*If you get the "Windows encountered a problem installing the drivers for your device" error, you'll need to enable unsigned driver installation.
You can follow this tutorial for installing unsigned drivers: https://www.maketecheasier.com/install-unsigned-drivers-windows10/


