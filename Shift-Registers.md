# Shift Registers
A shift register lets you use a single line to drive multiple outputs.  One application:  
Let's say you only have one output pin, but want to drive four LEDs.  You can use the strategy below to make this happen.

## High level
Here's an example, using a four bit shift register to drive four outputs.  Serial data is sent on Sout, and that data appears on the four Data lines (D3, D2, D1, and D0). 
![shift_simple](https://user-images.githubusercontent.com/43499190/46910813-82720a80-cf08-11e8-92f3-cf797f0370e3.jpg)  
We first send the blue "1", then the red "0", then the green "1", then the purple "1".  Those bits make their way to the appropriate data lines
## Looking inside (simple version)
So let's peek at what is going on inside.  
Our four-bit shift register has four "memory" elements...labeled below as R3, R2, R1, and R0.  
![shift_no_clk0](https://user-images.githubusercontent.com/43499190/46910815-82720a80-cf08-11e8-90fe-5d9fb43354a3.jpg)  
To start, we're gonna assume that each of those registers are zeroed out...hence the zero inside all of them.  
Whenever we grab an input, the data from each of these registers "shifts up" to the next register, and the input goes on the first register (R0).

###
Here's the first bit coming in:  the blue 1.  Note that it goes into R0, and the existing zeros all shift up.

![shift_no_clk1](https://user-images.githubusercontent.com/43499190/46910816-82720a80-cf08-11e8-8494-907ab282c7a6.jpg)
###
Second bit:  the red 0.  Note the blue 1 has now shifted up to R1.  

![shift_no_clk2](https://user-images.githubusercontent.com/43499190/46910817-82720a80-cf08-11e8-96a7-c356f863e9c2.jpg)
###
Third bit:  the green 1.  Blue 1 is now in R2, and Red 0 is now in R1.


![shift_no_clk4](https://user-images.githubusercontent.com/43499190/46910812-82720a80-cf08-11e8-9bf0-e8b6f967cc5b.jpg)
![shift_no_clk1](https://user-images.githubusercontent.com/43499190/46910816-82720a80-cf08-11e8-8494-907ab282c7a6.jpg)
##

![shift_no_clk4](https://user-images.githubusercontent.com/43499190/46910812-82720a80-cf08-11e8-9bf0-e8b6f967cc5b.jpg)
![shift_timiing](https://user-images.githubusercontent.com/43499190/46910814-82720a80-cf08-11e8-9a22-ea25a88f929a.jpg)
![shift_no_clk0](https://user-images.githubusercontent.com/43499190/46910815-82720a80-cf08-11e8-90fe-5d9fb43354a3.jpg)
![shift_no_clk1](https://user-images.githubusercontent.com/43499190/46910816-82720a80-cf08-11e8-8494-907ab282c7a6.jpg)
![shift_no_clk2](https://user-images.githubusercontent.com/43499190/46910817-82720a80-cf08-11e8-96a7-c356f863e9c2.jpg)