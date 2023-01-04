## early
Charles "Chuck" Moore is a computer scientist and inventor who is best known for his work on the Forth programming language. He developed Forth in the 1960s and 1970s, and it was initially used on mainframe computers and minicomputers. In the early days of Forth, it was common to use bit-banging techniques to communicate with hardware devices using the mainframe's parallel or serial ports. This allowed users to control the hardware directly from Forth without the need for additional hardware or device drivers. I'm not sure if there is a specific year or time frame that you are interested in, but Chuck Moore has been involved with Forth and its development for many decades.

2019 "Jim Robertson ... Interestingly, I found proof that the TEC-1 actually did support loading and parsing intel HEX files from the PC and actually had bi-directional bit-banged comms support at multiple baud rates. Therefore these things can be added to any revision without claims that it defeats the legacy scope of the TEC. ... Unfortunately, the source code is actually a barebones reconstruction from a disassembler and lacks comments. However, I tend to be able to read assembler as easy as plain English so it should be fun going through it all again. (Should I mention that I'm somewhat dyslexic?) :) I also found code that reminded me that I had plans to replace the EPROM with an EEPROM and so that new monitors could be "flashed" onboard the TEC. No UV eraser or, ahem, screwdriver required. There is code for a 8255 PPI based general purpose EPROM programmer included in the archive. Anyway, I've only glanced at the code so it all awaits a detailed review when I get home. Should be interesting!" (https://www.facebook.com/groups/AusVintage/search/?query=Interestingly%2C%20I%20found%20proof%20that%20the%20TEC-1&epa=SEARCH_BOX)

2020 Mark Jelic; I am building a BitBang Serial Interface using a 74LS244 and an EPROM to hold the code. I want to use it to communicate with a MAX7219 chip, which requires minimal components and is not difficult to interface with. However, I am considering using a 373 instead of a 244 because someone commented that a latch is not appropriate for input on the bus and it should be a buffer. I am not sure if the 272 can handle bit-banging. Someone else commented that a latch can be used as long as it is tri-state, but if the output control is high, the latch outputs all go to high impedance. Another person mentioned that the difference between using a 373 and a 244 is that when the 373 is addressed, the data is held stable during the read, while with a 244 the data may change during the read. The 373 is a tristate buffer with the ability to hold the data if desired, and it is not an edge-triggered latch like the 273.
![image](https://user-images.githubusercontent.com/58069246/210547705-199d9b20-4403-4d89-b16f-30b93a56e7e7.png)




the tec1 needs a serial port for many reasons and does have it in various forms, seen on the DAT; a simple read port, input is clipped between two diodes and comes in on a latch, output is on the speaker bit. bit bang is slow so a uart chip will speed it up and off load the cpu. 

## code examples  
- tec_times 1990, serial, 
- Southern Cross Computer (tec-1 clone) bitbang code
- bitbang from http://www.ganssle.com/articles/auart.htm
- RS2014 serial board
- tec1 bit band ,add a npn and 2 resistors
- the pc side is supported with an old com port or a USB-TTL cable that has embedded FT232R or PL2303TA inside cable, 
- or use a MAX232 board
  
## uses
- intel hex file uploader
  - https://github.com/SteveJustin1963/tec-SERIAL-LOAD
  - RS2014
  - https://github.com/SteveJustin1963/tec-Southern-Cross-Computer
- forth over serial, firth of forth, mint
- stream in or out to app 
- serial video, https://github.com/SteveJustin1963/tec-EYE
- data logging, https://github.com/SteveJustin1963/tec-DATA-LOG
- ppp protocol, https://github.com/SteveJustin1963/tec-TCPIP
- DCE serial device w/r/control
- digital radio tx, https://github.com/SteveJustin1963/tec-RTTY


## Iterate 
- rewrite in Forth, too slow? 1 order slower
- alternative https://github.com/SteveJustin1963/tec-BOOT-JM


## References
- http://labs.domipheus.com/blog/teensy-z80-part-1-intro-memory-serial-io-and-display/
- http://pages.cs.wisc.edu/~bolo/shipyard/3ins4th.html
- http://www.edaboard.com/attachment.php?attachmentid=82290&d=1351849308
- http://www.ganssle.com/articles/auart.htm
- http://www.interfacebus.com/Design_Connector_RS232.html
- https://cdn-shop.adafruit.com/datasheets/DS_PL2303TA_d20120504.pdf
- https://en.wikipedia.org/wiki/Bit_banging
- https://github.com/postfalk/z80/blob/master/z80asm/bootloader.asm
- https://github.com/SteveJustin1963/tec-BOOKS/blob/master/TE/Mag/tec_times_1990_03.pdf
- https://github.com/SteveJustin1963/tec-PPI
- https://raspberrypi.stackexchange.com/questions/1987/can-raspberry-pi-reliably-bit-bang-a-9600-baud-serial-and-is-there-example-code
- https://sourceforge.net/projects/realterm/files/Realterm/2.0.0.70/
- https://www.chiark.greenend.org.uk/~sgtatham/putty/
- RC2014 https://github.com/RC2014Z80/RC2014/tree/master/BASIC-Programs/hexload
