# RASPBERRY 3 Watchdog

sudo modprobe bcm2835_wdt

echo "bcm2708_wdog" | sudo tee /etc/modules-load.d/bcm2708_wdog.conf

sudo apt-get install watchdog