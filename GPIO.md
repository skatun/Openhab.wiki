sudo groupadd gpio
sudo usermod -aG gpio pi
su pi
sudo chgrp gpio /sys/class/gpio/export
sudo chgrp gpio /sys/class/gpio/unexport
sudo chmod 775 /sys/class/gpio/export
sudo chmod 775 /sys/class/gpio/unexport

module1
sudo sh -c 'echo "1" > /sys/class/gpio/export'
sudo sh -c 'echo "out" > /sys/class/gpio/gpio12/direction'
sudo sh -c 'echo "1" > /sys/class/gpio/gpio12/value'

bathroom
sudo sh -c 'echo "9" > /sys/class/gpio/export'
sudo sh -c 'echo "out" > /sys/class/gpio/gpio9/direction'
sudo sh -c 'echo "1" > /sys/class/gpio/gpio9/value'