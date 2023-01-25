# Welcome to the pib-software-setup wiki!

## Prepare SD card for Raspberry Pi 4

* Download raspberry Pi Imager:
  * for Ubuntu based Linux: [Linux Download](https://downloads.raspberrypi.org/imager/imager_latest_amd64.deb)
  * for Windows: [Download Windows](https://downloads.raspberrypi.org/imager/imager_latest.exe)
  * for macOS: [Download macOS](https://downloads.raspberrypi.org/imager/imager_latest.dmg)
* Insert your SD Card. WARNING: Everything will be erased from this card!
* Install imager on your system and start it
* Choose "Other OS"->"Ubuntu"->"Ubuntu 22.04 server ******(64 bit)******" for the OS

  IMPORTANT: Use the 64bit version. ROS2 can't be installed on a 32bit OS !
* Choose your SD Card as Target
* Press CTRL-Shift-X key for advanced settings and provide hostname, username and password, your WiFi SSID and WiFi password
* Then write the image with this advanced settings
* When finished remove SD card from your desktop system and put it into the raspberry pi and boot the pi.
* Check your router for the IP address of your new Raspberry Pi in your network.

## Preparation of your desktop system for ansible
* Install ansible on your system, e.g. on a Debian/Ubuntu system `apt install ansible`
* If not yet done, create a ssh key for your user, e.g. on a Debian/Ubuntu system `ssh-keygen -b 4096` and use the defaults
* Your public key will be at your home directory in `.ssh/id_rsa.pub`
* Clone the repository to a local directory, e.g. on a Debian/Ubuntu system `git clone <URL of respository>`
* Copy the content of the public key file to the template directory in the cloned repo into the file ssh.key
* Replace `<your_raspberrypi_fqdn>` with the IP address of your new pi in the file hosts.ini 
* Test the connection to your pi with the password you used at the preparation of the SD card of the Pi with the commands:
  * `ssh <your_raspberry_pi_username>@<your_raspberry_pi_hostname>`
  * `ssh <your_raspberry_pi_username>@<your_raspberry_pi_ip_address>`
* If the connection works you can upgrade the pi OS to the latest version of the packages on your pi with
  * `ssh <your_raspberry_pi_username>@<your_raspberry_pi_hostname> sudo apt update`
  * `ssh <your_raspberry_pi_username>@<your_raspberry_pi_hostname> sudo apt upgrade`
* Now run the following commands to prepare your Raspberry
  * for ansible on your desktop system in the repository directory: \
   `ansible-playbook --inventory-file hosts.ini firstrun.yml -l pib --ask-pass --ask-become-pass`
  * for ROS2 on your desktop system in the repository directory:\
   `ansible-playbook --inventory-file hosts.ini ros2.yml -l pib`
