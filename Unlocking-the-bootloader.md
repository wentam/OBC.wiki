**This will factory reset the device, wiping user data**

* Shut down the device if running
* Hold the down button followed by power button. You should see a black screen. We’re now in fastboot.
* With the device plugged into usb, run “fastboot oem unlock” as root
* Press power button once immediately upon running command
* Run fastboot getvar all and be sure it has unlocked: yes
* Run fastboot continue to boot device