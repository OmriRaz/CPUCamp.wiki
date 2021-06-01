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
 
The `Count Register` has 3 other connections as well.
The first one:
> `D` - Data In - Using this bus, we enter data into the flip flop.  
> `Q` - Data Out - Using this bus, the flip flop outputs its data.  
> `SCLR` - Clear - This signal is used to clear the flip flop, we don't use it so we enter the value `0` into it, because it is active high (which means that the flip flop will clear if the signal is `1`)

The initial data in the `Count Register` is `0`, and we start counting from `0`.  
Since we know the initial value stored in the `Count Register` (which means we know what's in the `D` bus), we'll follow the `Q` (Data Out) bus.  
It splits into 2 Directions.
First of all, the bus enters the `Adder`, which has 4 connections:
 
> `Cin` - Carry In - Its function is to receive a carry signal from another adder. Since we don't use another adder and we don't have a carry, we can set it to `0`.  
> `A[31:0]` - Input Data (From `Count Register`) - This is the number B is added to. (A+B)  
> `B[31:0]` - Input Data (Increment) - This is the number we add to A, since we want to increment A by 1 each iteration, we set B to 1. Both A and B are 32 bits wide.  
> `OUT[31:0]` - Output Data - This is the result of the addition of (A+B). It's 32 bits wide as well.



