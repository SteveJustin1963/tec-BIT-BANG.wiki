doc not finished

## Introduction
the tec1 benefits from adding a serial port, as first seen on the DAT add on; a simple bit-bang that emulates an asynchronous block at 2400 baud. input is clipped between two diodes and comes in on a latch, output is on the speaker bit

## Observe and Question 
with bit-banging done minimally, can we 
* go faster? 
* can it to work with other apps, such as forth, 
* range of apps to work with
* when do we need to swap to a uart? 
* compare to other bit bangs.


## Theory
https://en.wikipedia.org/wiki/Bit_banging

terminal > ascii > binary> latch > BB > buffer
## code examples  
* tec_times 1990, serial, https://github.com/SteveJustin1963/tec-BOOKS/blob/master/TE/Mag/tec_times_1990_03.pdf
* Southern Cross Computer (tec-1 clone) bitbang code
* bitbang from http://www.ganssle.com/articles/auart.htm
* RS2014

## Predict

## serial uses
* intel hex file uploader
  * https://github.com/SteveJustin1963/tec-SERIAL-LOAD
  * RS2014
  * https://github.com/SteveJustin1963/tec-Southern-Cross-Computer
* 3 token forth, https://github.com/SteveJustin1963/tec-3RS
* serial to firth of forth
* stream data from app into serial
* data logging
* serial video, https://github.com/SteveJustin1963/tec-EYE
* data logging, https://github.com/SteveJustin1963/tec-DATA-LOG
* ppp protocol, https://github.com/SteveJustin1963/tec-TCPIP
* DCE serial device w/r/control
* digital radio tx, https://github.com/SteveJustin1963/tec-RTTY



## Method
test between ibm and tec1, get a USB-TTL cable 
* has FT232R or PL2303TA inside cable, get from ebay, etc
* it has 4 wires, Red=+5V, Black=GND, White=RXD, Green=TXD (ignore RTS, CTS, DSR)
* add current limit resistors if needed, but can ignore for 5v system
* when u plug it into usb port, the pnp code loads drivers, so verifyu can see it with windows device manager or c:\cmd, then mode <cr>. 
* do a loop-back test, so ur terminal app like putty or tty, short link TX-RX, ie white to green pins, and type anything, it should echo to screen


 4. connect cable to 2 free ports on TEC-1 and GND,run TTY or PUTTY etc, link com port or USB-TTL-cable to free io line on TEC-1,  
 

* or true serial-serial, use MAX232 chip 
  
### Steps

## Test

## Report, figures, tables

## Results

## Discuss objectively, scientific significance 

## Conclusion 

## Acknowledgements
Jim Robertson
Chuck Moore
John hardy
Jack Ganssle
SCC


## Inspiration:
Forth books talk about Chuck using bit bang to get forth running on early mainframes.


2019 "Jim Robertson ... Interestingly, I found proof that the TEC-1 actually did support loading and parsing intel HEX files from the PC and actually had bi-directional bit-banged comms support at multiple baud rates. Therefore these things can be added to any revision without claims that it defeats the legacy scope of the TEC. ... Unfortunately, the source code is actually a barebones reconstruction from a disassembler and lacks comments. However, I tend to be able to read assembler as easy as plain English so it should be fun going through it all again. (Should I mention that I'm somewhat dyslexic?) :) I also found code that reminded me that I had plans to replace the EPROM with an EEPROM and so that new monitors could be "flashed" onboard the TEC. No UV eraser or, ahem, screwdriver required. There is code for a 8255 PPI based general purpose EPROM programmer included in the archive. Anyway, I've only glanced at the code so it all awaits a detailed review when I get home. Should be interesting!" (https://www.facebook.com/groups/AusVintage/search/?query=Interestingly%2C%20I%20found%20proof%20that%20the%20TEC-1&epa=SEARCH_BOX)


## References


http://www.edaboard.com/attachment.php?attachmentid=82290&d=1351849308

https://github.com/SteveJustin1963/tec-BOOKS/blob/master/TE/Mag/tec_times_1990_03.pdf

https://en.wikipedia.org/wiki/Bit_banging

http://www.ganssle.com/articles/auart.htm

RC2014 https://github.com/RC2014Z80/RC2014/tree/master/BASIC-Programs/hexload

https://github.com/SteveJustin1963/tec-PPI

https://www.chiark.greenend.org.uk/~sgtatham/putty/

https://sourceforge.net/projects/realterm/files/Realterm/2.0.0.70/

http://www.interfacebus.com/Design_Connector_RS232.html

https://cdn-shop.adafruit.com/datasheets/DS_PL2303TA_d20120504.pdf

http://pages.cs.wisc.edu/~bolo/shipyard/3ins4th.html

http://labs.domipheus.com/blog/teensy-z80-part-1-intro-memory-serial-io-and-display/

https://github.com/postfalk/z80/blob/master/z80asm/bootloader.asm

https://raspberrypi.stackexchange.com/questions/1987/can-raspberry-pi-reliably-bit-bang-a-9600-baud-serial-and-is-there-example-code

## Iterate, new hypotheses or predictions
1. rewrite in Forth
2. alternative https://github.com/SteveJustin1963/tec-BOOT-JM

 



