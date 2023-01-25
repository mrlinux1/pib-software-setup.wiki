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
* Press CTRL-Shift-X key for advanced settings and provide hostname, username and password, your WiFi SSID and WiFi password
* Then write the image with this advanced settings
* When finished remove SD card from your desktop system and put it into the raspberry pi and boot the pi.
* Check your router for the IP address of your new Raspberry Pi in your network.

## Preparation of your desktop system for ansible
* Install ansible on your system, e.g. on a Debian/Ubuntu system `apt install ansible`
* If not yet done, create a ssh key for your user, e.g. on a Debian/Ubuntu system `ssh-keygen -b 4096` and use the defaults
* Your public key will be at your home directory in `.ssh/id_rsa.pub`
* Clone the repository to a local directory, e.g. on a Debian/Ubuntu system:
  * `mkdir -p ~/projects/pib`
  * `cd ~/projects/pib`
  * `git clone https://github.com/pib-rocks/software-setup.git`

## Prepare the ansible files for your environment
* Go to the cloned repository `cd ~/projects/pib/software-setup`
* Copy the content of the public key file to the template directory into the file ssh.key (`cat ~/.ssh/id_rsa.pub > templates/ssh.keys`)
* Replace `<your_raspberrypi_fqdn>` with the IP address or fullqualified domain name(if your DNS works) of your new pi in the file `hosts.ini` 
* Test the connection to your pi with the password you used at the preparation of the SD card of the Pi with the commands:
  * `ssh <your_raspberry_pi_username>@<your_raspberry_pi_hostname>`, e.g. `ssh pib@pib.my.network`

  OR

  * `ssh <your_raspberry_pi_username>@<your_raspberry_pi_ip_address>`, e.g. `ssh pib@192.168.XXX.XXX`
  
  Use your user and password you provided in the advanced settings of the rpi-imager

  You can exit the connection with `exit` or CTRL-D

* Back on your desktop run the following commands to prepare your Raspberry

  * `ansible-playbook --inventory-file hosts.ini firstrun.yml -l pib --ask-pass --ask-become-pass`
  * `ansible-playbook --inventory-file hosts.ini ros2.yml -l pib`

* Now you can log into the pi without password with:

  * `ssh <your_raspberry_pi_username>@<your_raspberry_pi_hostname>`, e.g. `ssh pib@pib.my.network`

  OR

  * `ssh <your_raspberry_pi_username>@<your_raspberry_pi_ip_address>`, e.g. `ssh pib@192.168.XXX.XXX`

  * You should now be able to run `ros2`
