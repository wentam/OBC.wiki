When you try adb shell on a fresh boot, you will get “This adb server's $ADB_VENDOR_KEYS is not set” and it will not work. Follow the below instructions to unlock this:


* Hit the power/menu button and up button at the same exact time. Do it a few times so you’re sure you actually made it work.
* $ adb kill-server
* $ adb shell

**Stop. You can break stuff now. You are root. Let’s make recovery images and unlock the bootloader first.**

It might be worth exploring how to disable this so that adb shell always works without button combo every boot.
