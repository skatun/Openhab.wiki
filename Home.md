use this wiki to install [OLA](https://wiki.openlighting.org/index.php/OLA_Debian_/_Ubuntu)

sudo apt-get install libftdi-dev

sudo apt-get install ola-conf-plugins

Now you could need to add a udev rule (to have permissions on the device):

sudo gedit /etc/udev/rules.d/30-ftdidmx.rules

`#KERNEL=="ttyUSB*", MODE="0666" `

`# standard converter FTDI`
`#SYSFS{idVendor}=="0403", MODE="666", GROUP="plugdev"`

`#ola `

`SUBSYSTEM=="usb|usb_device", ACTION=="add", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", GROUP="plugdev"`

Disable all plugins in var/lib/ola/conf except of artnet and ftdi!!!

Plug the usb device first, then start olad -l3, enjoy :)

![](http://www.google.no/imgres?imgurl=http://www.xledlighting.co.uk/wp-content/uploads/RJ45-Architecture.jpg&imgrefurl=http://www.xledlighting.co.uk/led-technology/how-does-dmx-work/&h=280&w=480&tbnid=6DE36Bp3tARwqM:&docid=z03CyaC3AuSu1M&ei=rDxbVrLQKceesgGGsaOIDg&tbm=isch&ved=0ahUKEwiy1sfUmrbJAhVHjywKHYbYCOEQMwgcKAAwAA)
