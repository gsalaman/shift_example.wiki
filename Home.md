# Shift Registers
A shift register lets you use a single line to drive multiple outputs.  One application:  
Let's say you only have one output pin, but want to drive four LEDs.  You can use the strategy below to make this happen.

## High level
Here's an example, using a four bit shift register to drive four outputs.  Serial data is sent on Sout, and that data appears on the four Data lines (D3, D2, D1, and D0). 
![shift_simple](https://user-images.githubusercontent.com/43499190/46910813-82720a80-cf08-11e8-92f3-cf797f0370e3.jpg) 
 
We first send the blue "1", then the red "0", then the green "1", then the purple "1".  Those bits make their way to the appropriate data lines.  

Pretty cool, huh?  One input line to drive four outputs.  Note that we've picked "four outputs" arbitrarily...we can make that as big or as small as we want.  Want 16 outputs?  You just have to shift in 16 bits rather than four...but you are still doing that with only one line.

## Looking inside (simple version)
So let's peek at what is going on inside.  
Our four-bit shift register has four "memory" elements...labeled below as R3, R2, R1, and R0.  
![shift_no_clk0](https://user-images.githubusercontent.com/43499190/46910815-82720a80-cf08-11e8-90fe-5d9fb43354a3.jpg)  
To start, we're gonna assume that each of those registers are zeroed out...hence the zero inside all of them.  
Whenever we grab an input, the data from each of these registers "shifts up" to the next register, and the input goes on the first register (R0).

###  First bit
Here's the first bit coming in:  the blue 1.  Note that it goes into R0, and the existing zeros all shift up.

![shift_no_clk1](https://user-images.githubusercontent.com/43499190/46910816-82720a80-cf08-11e8-8494-907ab282c7a6.jpg)
###  Second bit
Second bit:  the red 0.  Note the blue 1 has now shifted up to R1.  

![shift_no_clk2](https://user-images.githubusercontent.com/43499190/46910817-82720a80-cf08-11e8-96a7-c356f863e9c2.jpg)
###  Third bit
Third bit:  the green 1.  Blue 1 is now in R2, and Red 0 is now in R1.
![shift_no_clk3](https://user-images.githubusercontent.com/43499190/47187883-0a825680-d2f3-11e8-896b-f4888821a3f1.jpg)

### Fourth bit
Fourth bit:  the purple 1.  Blue 1 is now in R3, Red 0 R2, Green 1 R1, and our purple 1 is in R0.  

![shift_no_clk4](https://user-images.githubusercontent.com/43499190/46910812-82720a80-cf08-11e8-9bf0-e8b6f967cc5b.jpg)  
Whew!  We're done...all four bits now available on the appropriate data lines!
## Timing


So how does the shift register know when to both store our input and shift the other values up?  Well, remember how I said that you can use one pin to do multiple outputs?  Well, I lied a little...for our application, we're gonna use a clock signal to let the circuit know *when* to do that sampling and shifting.  We put the serial bit on Sout, and then pulse the clock signal to let the circuit know to sample it.  

Here's a timing diagram showing all lines at the same time:
  
![shift_timiing](https://user-images.githubusercontent.com/43499190/46910814-82720a80-cf08-11e8-9a22-ea25a88f929a.jpg)  

Note that on the rising edge of Clk, we:
* Put R2 into R3.  (Goes out D3)
* Put R1 into R2.  (Goes out D2)
* Put R0 into R1.  (Goes out D1)
* Put Sout into R0.(Goes out D0)

## Data wiggle


This solutions is a standard shift implementation...for example, for the 74165 8-bit shift register.  Note that your Data lines are wiggling as the bits are shifting in...in the example above, D1 changes from 0 to 1 to 0 to it's final value of 1.  That wiggle may be okay for whatever you've got looking at D1, but it may not.  

Example:  let's say we're using this to control four LEDs.  We want to go from:  
ON ON OFF OFF  
to   
ON OFF ON OFF  
To get to this state, we need to shift: 1, 0, 1, 0.  However, that shifts the previous state, so our LEDs will go through the following:  
START:  ON ON OFF OFF  
Shift 1: ON OFF OFF ON  
Shift 0: OFF OFF ON OFF  
Shift 1: OFF ON OFF ON  
Shift 0: ON OFF ON OFF    
Note that to get to our desired state, the LEDs have "blinked" through incorrect states.  
[redo this with a better color-coded diagram...]  

To avoid this, we can put in a series of "latches".  These are elements that store 1 bit.  If they detect a rising-edge on the latch signal, they store the bit on the input (and present it at the output)...otherwise they're just presenting the previously stored bit.

So, in the example above, we can do our four shifts, and then latch the data.
[example pic goes here]
