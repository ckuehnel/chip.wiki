# Installation steps after flashing new OS

At delivery my C.H.I.P. controller had Linux 4.3 installed. After some first experiments you should update the OS to 4.4 actual today.

My development PC uses Windows 10 and therefore it is easy to use the WebFlasher from getchip.com. I use the C.H.I.P. in headless mode and installed that OS version. After successful update you should have a Kernel 4.4 on your device.

You can connect the C.H.I.P. controller as serial device via USB to your PC. I use PuTTY as SSH client for terminal access.
Windows's Device Manager shows the used port and you can connect with 115200 Baud.

At first I switched off the heartbeat LED by

`$ echo none | sudo tee /sys/class/leds/chip\:white\:status/trigger`

As next we have to connect to the Internet

`$ nmcli device wifi list` \
`$ nmcli device wifi connect '(your wifi network name/SSID)' password '(your wifi password)' ifname wlan0`

and update our system

`$ sudo apt-get update` \
`$ sudo apt-get upgrade` \
`$ uname –a` \
`Linux chip 4.4.13-ntc-mlc #1 SMP Tue Dec 6 21:38:00 UTC 2016 armv7l GNU/Linux`

