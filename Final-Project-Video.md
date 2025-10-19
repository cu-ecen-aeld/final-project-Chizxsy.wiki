# Overview
Welcome to the submission page for the Advanced Linux Embedded Systems course. This solo project involved creating Buildroot recipes and using the Raspberry Pi .config, in addition to implementing the drivers required to send data to and from a 3D printer.

# Video
Video link: [Demo Video](https://youtu.be/iY6ORxbROTU)

# Challenges
There were many challenges throughout this project. My first goal was to capture data that the printer transmits using screen and try to replicate that on the Raspberry Pi.

To overcome this challenge, IOCTl was used to send a reset command to the printer. After that command was send, the printer immediately sends its startup data over the serial port. Adding IOCTL ensure that the program would have enough time to be ready to read data from the 3D printer.  

Another major challenge was using teletypewriter. Given that there are so many flags to control very specific port settings such as parity, timeout period, and the data width among others. I used the man page, Windows device manager, and some code from Real Time Embedded Systems (RTES). 

# Learning
  