# Welcome to the pib-software-setup wiki!

## Prepare SD card for Raspberry Pi 4

* Download raspberry Pi Imager:
  * for Ubuntu based Linux: [Linux Download](https://downloads.raspberrypi.org/imager/imager_latest_amd64.deb)
  * for Windows: [Download Windows](https://downloads.raspberrypi.org/imager/imager_latest.exe)
  * for macOS: [Download macOS](https://downloads.raspberrypi.org/imager/imager_latest.dmg)
* Insert your SD Card. WARNING: Everything will be erased from this card!
* Install imager on your system and start it
* Choose "Other OS"->"Ubuntu"->"Ubuntu 22.04 server ******(64 bit)******" for the OS

  IMPORTANT: Use the 64bit version. ROS2 can't be installed on a 32bit OS!

* Choose your SD Card as Target
* Press CTRL-Shift-X key for advanced settings and provide hostname, username and password, your WiFi SSID, WiFi password and your Country
* Then write the image with this advanced settings
* When finished remove SD card from your desktop system and put it into the raspberry pi and boot the pi.
* Check your router for the IP address of your new Raspberry Pi in your network.

## Preparation of your desktop system for ansible
* Install ansible on your system, e.g. on a Debian/Ubuntu system `apt install ansible`
* Clone the repository to a local directory, e.g. on a Debian/Ubuntu system

  ```git clone <URL of respository>```

## Prepare the ansible files for your environment
* Run the following command:

  ```ansible-playbook --inventory-file hosts.ini config.yml```

  You will be asked for the username and IP Address of your Raspberry Pi and your desktop/development machine (could also be a VM)

* Test the connection to your pi with the password you used at the preparation of the SD card of the Pi with the commands:
  * ```ssh <your_raspberry_pi_username>@<your_raspberry_pi_hostname>```, e.g. ```ssh pib@pib.my.network```

  OR

  * ```ssh <your_raspberry_pi_username>@<your_raspberry_pi_ip_address>```, e.g. ```ssh pib@192.168.XXX.XXX```
  
  Use your user and password you provided in the advanced settings of the rpi-imager

  Now you are on your pi and you should upgrade the pi OS to the latest version of the packages with
 
  * ```sudo apt update```

  * ```sudo apt upgrade -y```

    At the end there is a message that you should reboot your pi. Click "OK".

    Then there is a page with services to be restarted. Use the defaults and click "OK".
 
  * ```reboot```

  Now the pi should reboot with the latest kernel.

  Repeat these steps (`ssh` to pi, `apt update` and `apt upgrade` until there are no more packages to upgrade)

* Back on your desktop run the following commands to prepare your Raspberry

  * ```ansible-playbook --inventory-file hosts.ini firstrun.yml -l pib --ask-pass --ask-become-pass```
  * ```ansible-playbook --inventory-file hosts.ini ros2.yml -l pib```

* Now you can log into the pi without password with:

  * ```ssh <your_raspberry_pi_username>@<your_raspberry_pi_hostname>`, e.g. `ssh pib@pib.my.network```

  OR

  * ```ssh <your_raspberry_pi_username>@<your_raspberry_pi_ip_address>`, e.g. `ssh pib@192.168.XXX.XXX```

  * You should now be able to run

    ```ros2```
 

