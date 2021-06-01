## Blink

***

The most common first project, the "Hello World!" of electronics, is making an LED blink.  
This tutorial explains how to blink an LED, and the logic behind it.

The logic:

![](https://github.com/OmriRaz/CPUCamp/blob/main/WikiData/blinkschematic.png)

Looks complicated, but it's quite simple when you break the schematic down to individual parts.

The first (and only) input is the 50MHz clock. The signal is called CLK_50.
We'll use that clock signal and divide it to get the clock we want.
First of all, the clock line enters the `Count Register`.
The `Count Register` acts like a type of memory, It's built from flip flops, which will be explained in another tutorial.  
It stores the current iteration of the loop. 
***
### `Count Register`
The `Count Register` has 3 other connections as well.
The first one:
> `D` - Data In - Using this bus, we enter data into the flip flop.  
> `Q` - Data Out - Using this bus, the flip flop outputs its data.  
> `SCLR` - Clear - This signal is used to clear the flip flop, we don't use it so we enter the value `0` into it, because it is active high (which means that the flip flop will clear if the signal is `1`).

The initial data in the `Count Register` is `0`, and we start counting from `0`.  
Since we know the initial value stored in the `Count Register` (which means we know what's in the `D` bus), we'll follow the `Q` (Data Out) bus.  
It splits into 2 Directions.
First of all, the bus enters the `Adder`:
 ***
### `Adder`
The Adder has 4 connections:  

> `Cin` - Carry In - Its function is to receive a carry signal from another adder. Since we don't use another adder and we don't have a carry, we can set it to `0`.  
> `A[31:0]` - Input Data (From `Count Register`) - This is the number B is added to. (A+B)  
> `B[31:0]` - Input Data (Increment) - This is the number we add to A, since we want to increment A by 1 each iteration, we set B to 1. Both A and B are 32 bits wide.  
> `OUT[31:0]` - Output Data - This is the result of the addition of (A+B). It's 32 bits wide as well.  

The adder's only purpose is to increment `A[31:0]`'s value by 1.  
The output data from the adder enters the `Bus Multiplexer`:  
***
### `Bus Multiplexer`

The `Bus Multiplexer` selects which bus enters the `Count Register`.
It acts like a railroad switch, for example, In Position number 1, Train number 1 will enter the train station, but in position number 2, train number 2 will enter the train station.

We use it to reset the data of the `Count Register`.
It has 4 connections: 

> `0` - Connects to the `Adder`'s output.  
> `1` - Connects to a constant value of 0 (32 bits wide).  
> `Position` - The blue line controls which input (`0` or `1`) connects to the output.  
> `Output` - Connects directly to the Data bus of the `Count Register`  

The `Position` is determined by the `Compare if equal` block:
*** 
### `Compare if equal`

The `equal` block, does one thing: checks both of the values in it's inputs are equal. It works like an and gate:
It will only output `1` if both of the inputs are equal.  
The first input is the data stored in the `Count Register`, and the other is connected to a constant value of (50,000,000 in hex).  
Why 50,000,000? The input clock of the board is 50MHz (which means the state changes 50,000,000 times per second).    
If we want to create a 1Hz clock, we need to until 50,000,000 times, while the value in the `Count Register` increments by 1 each 1/50,000,000 seconds.

Once the data in the `Count Register` hits 50,000,000, the values are equal, and the `OUT` signal changes to `1`.
When that happens, two things happen: 
1. The `Bus Multiplexer` switches the data back to 0, and the count starts over again.  
2. The `Output Buffer` gets enabled.
Now we have a 1Hz clock, but we can't blink the LEDs yet. To assign the 1Hz clock to the LEDs, we need to create a "buffer":
***
### `Output Buffer`

Since we can't change the value of a wire (output) directly in an `always` block, we use a "buffer":
We create a register, and we assign the 1Hz clock we got from the circuit to it.
Now we can assign the LED to the register we created (outside of the loop), and finally get a blinking LED.  
We can't see the actual loop, or any of the definitions of the circuit, because they're written in code.  
The code will be explained in the next tutorial.   




