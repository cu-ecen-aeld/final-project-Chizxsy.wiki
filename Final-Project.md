# Overview
Raspberry Pi based 3D printer server. This project combines many different elements of our coursework to send Gcode commands and files to a 3d printer via sockets and USB. In order to update this printer and bring it into the 'modern' era, it will need to send image data back to the client to monitor print status. 

Goals:
- Send Gcode from a client device running JS to a TCP/IP server in C/C++ running on the Pi.
- Send image data back to the client to monitor prints.

Diagram:

**Client device** <--- _TCP/IP_ ---> **RPi 3b+** <--- _USB Cable_ ---> **Prusa**


# Target Build System
Buildroot
# Hardware Platform
- Raspberry Pi 3b+
- Printrboard G2 (atmel atsam3x8ea)
# Open Source Projects Used
- None

# New Content
- Termios / Teletypewriter (TTY)

# Previously Discussed Content
- Sockets
- Device Drivers
- System Calls
- IOCTL
- Select
# Shared Material
# Source Code Organization
This is a solo project. All source code can be found in the [final project repository](https://github.com/cu-ecen-aeld/final-project-Chizxsy)
# Schedule Page
Please see the schedule [here](https://github.com/users/Chizxsy/projects/3/views/1)
