Welcome to the tec-BANG wiki!

Bit Bang Serial without UART. use a free port and  USB to TTL serial converter cables. 
FT232R chip is in cable. 

## Abstract
Bitbang serial without hardware

## Introduction
use serial for io

use for bootloader

use for token control



## Observe and Question 
Transfer hex easier than keypad, How to transfer IDE code to TEC1 ?

## Theory
uploading via serial port
A half duplex input only serial with uploaded copes code to memory
Then when add go go, then start proper bitbang.	

Need bit bang code with simple uploader. 
The TEC1 is an assembler based machine and needs compiled code to run. Code can be generated a number of ways:
Hand assembled opcodes
IDE for ASM, such as oshonsoft, http://asm80.com, TASM, etc
IDE for C, eg SDCC (Small Device C Compiler), etc 



## Predict
Try bit-bang serial with UART, this overcomes initial step of getting code into tec1. After code loaded, start from add, go, go. 


## Method




## References:

2019 "Jim Robertson ... Interestingly, I found proof that the TEC-1 actually did support loading and parsing intel HEX files from the PC and actually had bi-directional bit-banged comms support at multiple baud rates. Therefore these things can be added to any revision without claims that it defeats the legacy scope of the TEC. ... Unfortunately, the source code is actually a barebones reconstruction from a disassembler and lacks comments. However, I tend to be able to read assembler as easy as plain English so it should be fun going through it all again. (Should I mention that I'm somewhat dyslexic?) :) I also found code that reminded me that I had plans to replace the EPROM with an EEPROM and so that new monitors could be "flashed" onboard the TEC. No UV eraser or, ahem, screwdriver required. There is code for a 8255 PPI based general purpose EPROM programmer included in the archive. Anyway, I've only glanced at the code so it all awaits a detailed review when I get home. Should be interesting!"

https://www.chiark.greenend.org.uk/~sgtatham/putty/


http://www.interfacebus.com/Design_Connector_RS232.html

https://cdn-shop.adafruit.com/datasheets/DS_PL2303TA_d20120504.pdf

http://pages.cs.wisc.edu/~bolo/shipyard/3ins4th.html

http://pygmy.utoh.org/3ins4th.html

We take and adapt bitbanging from Ganssle and ide in oshonsoft. 

We setup a serial TTY app ( there are many) on the PC, we use PUTTY and interface it to the TEC1 via a serial cable. My Win7 PC does not have a dedicated COM port with RS232 and besides those voltages are not TTL, this would need a “level shifter to convert TTL to RS-232 with a MAX232 chip”. We can skip this and just use a USB-TTL cable, that has a built in PL2303TA USB to Serial Bridge Controller. We can add current limit resistors for protection if needed. My cable from Ebay has 4 wires; Red=+5V, Black=GND, White=RXD and Green=TXD. Others may have extra wires for RTS, CTS, DSR etc. When this cable is pushed into the USB port, Win7 will find and install a driver for it.

Next we verify the COM port
press Start Run and type  “cmd”, enter
You will get a DOS box, then type in c:/mode, enter



Bitbang

IDE

www.oshonsoft.com/z80.html or www.asm.80.com

Choose TEC1 port number and bit mask 

Mod source, choose port and BAUD

Debounce IO

http://labs.domipheus.com/blog/teensy-z80-part-1-intro-memory-serial-io-and-display/

Enter hex into TEC1 keypad (add to ROM ?)
Or via bennvenn.myshopify.com/pages/eprom-emulator
Add RAM stack
Connect USB-TTL to PC 
Auto install win drivers
Install PUTTY on PC
Do loopback test TX to RX
Connect TTL end to TEC1
Upload HEX via serial

download them with tokens; 
fetch a byte, 
store byte 
run [those] subroutine 

Similar to RC2014 
serial upload of hex and run code

controls - BBSC
Link USB-TTL to free port on TEC1
Run  code
Press tec1 to start read
Send hex via terminal
Later send Firth of Forth, next project 

## Test

## Report, figures, tables

## Results

## Discuss objectively, scientific significance 

## Conclusion 

## Acknowledgements

## References
www.ganssle.com/articles/auart.htm
www.oshonsoft.com/z80.html 
www.asm.80.com
https://github.com/postfalk/z80/blob/master/z80asm/bootloader.asm


## Iterate, new hypotheses or predictions
3ins4th
3 token control
These 3-instructions are a pre-Forth; a tokenized instructions set to allow any host to interact with the TEC1. 
The host sends a single byte code to the TEC1. 
The 3 instructions are; 
XC@  fetch a byte code 01
XC!  store a byte code 02
XCALL jump to a subroutine code 03
and any other code is ignored. 

When the host wants to read a byte it first sends the 01 code to indicate an XC@ instruction and then sends two more bytes to tell the TEC1 which address should be read. 
Upon receiving the 01 code the TEC1 executes the XC@ instruction, which collects the two byte address, reads the byte at that address, and sends the value to the host. 
The XC! instruction works similarly. The host sends the 02 code followed by two bytes for the address and one byte for the value to be stored. 
For the XCALL instruction the host sends the 03 code followed by two bytes for the address. Using the XC! instruction you can download short subroutines for testing, or long programs if the target has enough RAM., or program onboard EEPROM if present. Once the routine is downloaded, the host can send the XCALL instruction to cause the TEC1 to jump to the newly downloaded routine. If the routine ends with a return instruction (RTS) then control will automatically return to the 3-instruction monitor.”

===

