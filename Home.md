# Installation guide for running Robot Operation System (ROS) on a Raspberry Pi.
The Robot operating system ROS can run on a raspberry pi that has a linux distribution installed. The ROS community provides wide support for the Ubuntu version of linux, so this guide will first walk through the steps for installing Ubuntu on a raspberry Pi.
## Hardware and Compatibility
I often find myself wondering if the guides I am reading on the internet will work with my specific setup, so upfront I would like to address the question "what exactly is the setup you are using?"
I have followed these steps on a raspberry pi 4b [raspberry-pi-versions](https://pimylifeup.com/raspberry-pi-versions/)![raspberry pi  4b](https://pi.lbbcdn.com/wp-content/uploads/2021/09/Raspberry-Pi-4-Model-B-Version.jpg)
I will install the latest ROS supported version of Ubuntu which at the time of writing (2022)[Ubuntu Server 20.04.4 LTS](https://ubuntu.com/download/raspberry-pi) This version of Ubuntu will be paired with the ROS version [foxy-fitzroy](https://docs.ros.org/en/foxy/index.html)
## Installing Ubuntu on Raspberry Pi 4B
I am primarily following the guide available on [https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#1-overview](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#1-overview), but will highlight the steps here below as well.
### Download the Ubuntu . img file
Navigate to [https://ubuntu.com/download/raspberry-pi](https://ubuntu.com/download/raspberry-pi) and download the proper .img file.There are desktop versions and server versions, the primary difference is how you interact with your raspberry pi. The desktop version of Ubuntu will provide a GUI similar to that of windows, where the server version will require you to interact through the command prompt. Since I will mostly be using SSH to interact with my raspberry pi, I chose the server version 20.4.4
The img download whould result in a .xz file in your downloads directory. This is simply a type of compression file used on linux similar to a .zip file. Users are on their own for decompressing .xz files depending on their OS.
### Flash the ubuntu .img file to your raspberry pi sd card.
Again this is fairly OS dependent, but [prepare the sd card](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#2-prepare-the-sd-card) has good instructions. Since I am using a chromebook, I followed a different approach to flash the ubuntu img to my sd card. Chrome OS has a recovery utility useful for preparing the SD card. The recovery utility expects an .img file zipped up in  a.zip archive. After extracting the .xz file, zip it up. Open the recovery utility tool on chromebook and click the gear icon in the top right. Select "Use local image"![settings.png](https://willhaley.com/assets/setup-raspberry-pi-chromebook/recovery.png)
Navigate to your .zip file and select the sd card from the drop down menu.
## Configure your wifi network
It may be easiest to connect your raspberry pi to a screen with a keyboard for this step. Allegedly you can modify the network-config file in system-boot on your newly flashed sd card, but this never worked for me. Eject the newly flashed sd card, insert it into your raspberry pi plug in a screen and a keyboard and boot it up.
Navigate to /etc/netplan and create a .yaml file for configuring the network. .yaml files are very particular about spacing so caution must be used. Some file editing programs will use tab characters instead of spaces which will make it so your .yaml file cannot be parsed.
My file looks like this.
```
network:
    ethernets:
        eth0:
            dhcp4: true
    version: 2
    wifis:
        wlan0:
            dhcp4: true
            access-points:
                "marauders-map5G":
                    password: "up2nogood"
```
Next run
`sudo netplan --debug apply`
You can ping a web server to check that your internet connection is working properly.
To apply your new network settings.
## SSH
You should now be able to use ssh to connect to your raspberry pi provided it is on the same network as your client device. Find the IP address assigned by your router to your raspberry pi then a client can connect using
`ssh ubuntu@<ip-address>`
The default username and password is "ubuntu". You should change this immediately. 
## Install ROS on your raspberry pi
If you don't want a GUI installed alongside ROS it is important that you do not install the full version of ROS. This may matter for raspberry pis with limited available memory. Simply follow the instructions provided by ros.org for installing ROS with Debian packages. Take care to install the base version if you do not want a GUI installed as the desktop version has some GUI dependencies and will (incorrectly) install a GUI on your raspberry pi.
[https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html](https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html)
