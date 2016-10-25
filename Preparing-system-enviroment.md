## Operating System
As this project uses [Raspberry Zero](https://www.raspberrypi.org/products/pi-zero/) I'm gonna utilize Raspbian Jessy Lite distro based on Debian Jessie. 

Recent image file and instruction how to write it on SD Card you can always find on [Raspberry.org download section](https://www.raspberrypi.org/downloads/raspbian/).

Next steps are:
* Perform basic steps to configure new system like changing user's default password, expand partition to whole SDcard space.
* I've got mobile hotspot working in my car, so I configured Wi-Fi connection.
My system works as OpenVPN client of my Home Network. It allows me to easily connect to car via ssh _(optional step)_
* As Raspberry Zero has enought amont of RAM memory for our purposes I decided to [disable SWAP service](https://www.element14.com/community/thread/21377/l/how-do-i-permanently-disable-the-swap-service?displayFullThread=true) in the system to minimalize SD Card degradation _(see another useful topic [Prevent SD-Card Corruption](https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=36533))_

## Raspberry Pi's built-in Broadcom sound chip
> Sometimes it is useful to disable the Raspberry Pi's built-in Broadcom sound chip before installing a new USB sound card so as to make it easier to troubleshooting the new USB sound card. _([Instructables.com](http://www.instructables.com/id/Disable-the-Built-in-Sound-Card-of-Raspberry-Pi/?ALLSTEPS))_

Even if Raspberry Zero doesn't have analog 2.5" jack output Broadcom sound chip is visible by the system.
To simplify future operations on USB DAC adapter I disabled built-in chip.



