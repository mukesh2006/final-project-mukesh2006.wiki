# Overview

This page provides an overview of Mukesh's contribution to the AESD Final Project IoT-Enabled GPIO Control: Integrating Kernel Modules and Web Server in a Yocto Build for Raspberry Pi. In this project, I integrated a custom kernel module to control the Raspberry Pi's GPIO via a web server running on a Yocto-built Linux system. The implementation demonstrates a practical IoT application with potential uses in smart home automation and other embedded control systems.

# Video Outline
[Video: IoT-Enabled GPIO Control](https://www.youtube.com/watch?v=w6oUf6kyHFA) 

The video demonstrates:
* Setup and Hardware Integration: Configuring the Raspberry Pi hardware and integrating it with the home network.
* Yocto Build Environment: How I added new Yocto layers to install the web server and incorporated custom layers for GPIO drivers.
* Kernel Module Integration: Creating and auto-loading the GPIO kernel module at boot time to respond to TCP/IP commands.
* Communication Interface: How the web server handles user requests over TCP/IP and interacts with the GPIO module. 

## Challenges
My most difficult challenge when implementing this project were:
* Hardware Integration: Configuring Raspberry Pi with the router was challenging which required detailed troubleshooting and consultation of documentation of the router.
* Permission Issues: The web server initially lacked the permissions needed to control the GPIO via the kernel module. I resolved this by correctly assigning permissions to both the driver and the web server.


## Lessons Learned
The most important topics I learned from this project were:
* Embedded System Debugging: Developing strong troubleshooting skills to debug hardware and software integration issues.
* Yocto Build Customization: Gaining hands-on experience with Yocto layers and understanding how to integrate additional components like web servers and kernel drivers.
* Permission Management: Recognizing the critical role of proper permissions in embedded Linux environments to ensure smooth interaction between user-space applications and kernel modules.

## Project Repository
For more details, please refer to the complete project repository:
[GitHub Repository](https://github.com/mukesh2006/final-project-mukesh2006)

