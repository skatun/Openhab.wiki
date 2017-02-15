use this wiki to install [OLA](https://wiki.openlighting.org/index.php/OLA_Debian_/_Ubuntu)

sudo apt-get install libftdi-dev

sudo apt-get install ola-conf-plugins

To start,stop and restart Ola...
sudo /etc/init.d/olad restart

to start on boot:
sudo dpkg-reconfigure ola

Now you could need to add a udev rule (to have permissions on the device):


https://wiki.debian.org/HowToIdentifyADevice/USB


sudo gedit /etc/udev/rules.d/30-ftdidmx.rules

`#KERNEL=="ttyUSB*", MODE="0666" `

`# standard converter FTDI`
`#SYSFS{idVendor}=="0403", MODE="666", GROUP="dialout"`

`#ola `

`SUBSYSTEM=="usb|usb_device", ACTION=="add", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", GROUP="dialout"`

Disable all plugins in var/lib/ola/conf except of artnet and ftdi!!!

Plug the usb device first, then start olad -l 3, enjoy :)

[Pinout DMX ](http://www.xledlighting.co.uk/led-technology/how-does-dmx-work/)
