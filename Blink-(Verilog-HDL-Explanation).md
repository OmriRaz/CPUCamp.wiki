
One of the most common projects for beginners, is the Blink project.  
It's the "Hello World!" of electronics.  
The blink project can help with understanding clocks, I/Os and a lot more.


To open your project with Quartus Prime, open the Blink.qar file and extract it using the built in wizard in Quartus.

After extracting the .qar file, you'll get 3 files:
 *  **Blink.qpf** - This file is the main project file. To open your project, open the .qpf file. 
 *  **Blink.qsf** - This file contains important project settings, such as pin assignments and voltage levels. 
 *  **Blink.v** - This file is the main Verilog file, which contains the code for our project. This is the only file you should edit / modify. 
 
***

## **Getting started with the code**

Unlike regular microcontrollers or computers, which are programmed using programming languages,     
FPGAs are programmed using a Hardware Description Language (HDL).    
The most common HDLs are `Verilog` and `VHDL`, this tutorial is based on the Verilog HDL.    

First of all, we need to create our module.     
Modules are blocks of code, which are used to program the FPGA.     
They can be embedded in other modules, but our code is built from only one module.     
```verilog
module Blink(  
	input		CLK_50, //Defining the clock as an input (The onboard clock of the Kiwi and the DE10-Lite is 50MHz)   
	output	[7:0]	LED  	//Defining the 8 built in LEDs on the Kiwi / DE10-Lite
);
```

Inside of the module, we need to define the inputs and outputs for our projects.  

This projects requires only two definitions of I/Os:  
1. `CLK_50`: This input provides the 50MHz clock signal we need for the project.    
2. `LED`: These outputs are connected to the 8x Onboard LEDs of the Kiwi / DE10-Lite.  

After we've defined the inputs and outputs, we need to create the clock divider (If we want a 1Hz Clock, we need to divide the input clock by 50,000,000).  
We can divide the clock by counting to 50,000,000.  
Each time we detect a positive edge on the clock input (Changes from 0 to 1) we increment the counter by 1.  

```verilog
reg [32:0] counter = 0; //Creating a register for counting the number of times the loop repeats itself
reg state = 0;		//Creating a register for the LED's state (On or Off)

always @ (posedge CLK_50)   //Each time a positive edge on the clock signal is detected, the code inside of the loop is executed
begin                       //The loop iterates 50 million times a second, because the clock input is 50MHz
	counter <= counter + 1; //Each time the loop iterates, the counter register is incremented by 1
	if(counter == 50000000) //For a 1Hz clock (one state change per second) we need to count until 50,000,000 (because of the 50MHz clock),
			        //and when the counter hits 50,000,000, we change the state of the LED and reset the counter back to zero. 
	begin
		state <= ~state; //Invert the state (If the state was 0, invert it to 1, vice versa)
		counter <= 0;	 //Reset the counter
	end	 	
end

```

Now we have a 1Hz clock, but it's not connected to anything.

In order to assign the 1Hz clock to one of board's LEDs, we have to assign the LED's state to the `state` register  
```verilog
assign LED[0] = state;  //Assign the first LED's state to the state register
```

And thats it! you can now compile the code and [program](https://github.com/OmriRaz/CPUCamp/wiki/Programming-your-FPGA-board) your board.

The complete code and project files can be found [here](https://github.com/OmriRaz/CPUCamp/tree/main/Samples/Blink/HDL).


Complete code:
```verilog

module Blink(
	input		CLK_50, //Defining the clock as an input (The onboard clock of the Kiwi and the DE10-Lite is 50MHz)  
	output	[7:0]	LED  	//Defining the 8 built in LEDs on the Kiwi / DE10-Lite
);


reg [32:0] counter = 0; //Creating a register for counting the number of times the loop repeats itself
reg state = 0;		//Creating a register for the LED's state (On or Off)
assign LED[0] = state;  //Assign the LED's state to the state register
assign LED[7:1] = 7'b1111111; //turn off the unused LEDs (1 means that the led is OFF)


always @ (posedge CLK_50)  	//Each time a positive edge on the clock signal is detected, the code inside of the loop is executed
begin                      	//The loop iterates 50 million times a second, because the clock input is 50MHz
	counter <= counter + 1; //Each time the loop iterates, the counter register is incremented by 1
	if(counter == 50000000) //For a 1Hz clock (one state change per second) we need to count until 50,000,000 (because of the 50MHz clock),
				//and when the counter hits 50,000,000, we change the state of the LED and reset the counter back to zero. 
	begin
		state <= ~state; //Invert the state (If the state was 0, invert it to 1, vice versa)
		counter <= 0;	 //Reset the counter
	end	 	
end
endmodule
```