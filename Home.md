**To be organized, here's some copypasta:**

The elemnt bolt runs android 5.1. It’s basically a smartphone with a very small form-factor, no phone radio, a simple monochrome display, and hardware dedicated to the task of being a bike computer.

## Known hardware:
* Wifi/bluetooth radio radio (bluetooth smart supported)
* GPS (noticeably faster and more accurate than typical phone GPS)

## To adb shell into the device:

We can adb shell into the device.

When you try adb shell on a fresh boot, you will get “This adb server's $ADB_VENDOR_KEYS is not set” and it will not work. Follow the below instructions to unlock this:


* Hit the power/menu button and up button at the same exact time. Do it a few times so you’re sure you actually made it work.
* Unplug the device if plugged in
* Plug the device back in
* $ adb shell

**Stop. You can break stuff now. You are root. Let’s make recovery images first.**


The device runs the fastboot bootloader. It is locked from factory, but if we unlock we can use recovery images!

## Decide what partitions we want to back up
$ cat /proc/mounts will list partitions and their mount points. You will need the partition full filepaths (probably /dev/block/platform/mtk-msdc.0/by-name/something)
We should back up at least system, boot, recovery, and nvdata. Probably userdata as well. I just did every single partition on the device myself.

## Make recovery image for every partition we want to back up:
* adb pull [block device path] partition-name.img
* repeat for every partition you want to back up

## Back up any data you want to keep:
* Rides
* Settings

## Unlock the bootloader so you can restore a recovery image if needed (this will wipe all user data from the device):
* Shut down the device if running
* Hold the down button followed by power button. You should see a black screen. We’re now in fastboot.
* With the device plugged into usb, run “fastboot oem unlock” as root
* Press power button once immediately upon running command
* Run fastboot getvar all and be sure it has unlocked: yes
* Run fastboot continue to boot device

## To restore a recovery image:
* Boot into fastboot same as before (down button and power button)
* With the device plugged into usb, run “fastboot flash:raw [partition] [img]”
* Run fastboot continue when done to continue booting

You can now launch any activity you wish. Androidscreencast for remote control

## Wifi
The com.wahoofitness.bolt process turns wifi off over and over. It only turns it on for updates.

For free tinkering, kill both com.wahoofitness.bolt and com.wahoofitness.boltlauncher

You can turn on wifi with “$ svc wifi enable” over adb shell


## USB host?
Device config suggests usb host is available, but I’m not having any luck with mouse. My OTG cable might suck. Further tinkering needed.

## com.wahoofitness.bolt package

You can listen with a BroadcastReceiver for these actions:
* com.wahoofitness.bolt.buttons.center_button.down
* com.wahoofitness.bolt.buttons.center_button.up
* com.wahoofitness.bolt.buttons.center_button.pressed
* com.wahoofitness.bolt.buttons.center_button.long_pressed
* com.wahoofitness.bolt.buttons.right_button.down
* com.wahoofitness.bolt.buttons.right_button.up
* com.wahoofitness.bolt.buttons.right_button.pressed
* com.wahoofitness.bolt.buttons.right_button.long_pressed
* com.wahoofitness.bolt.buttons.left_button.down
* com.wahoofitness.bolt.buttons.left_button.up
* com.wahoofitness.bolt.buttons.left_button.pressed
* com.wahoofitness.bolt.buttons.left_button.long_pressed
* com.wahoofitness.bolt.buttons.up_button.down
* com.wahoofitness.bolt.buttons.up_button.up
* com.wahoofitness.bolt.buttons.up_button.pressed
* com.wahoofitness.bolt.buttons.up_button.long_pressed
* com.wahoofitness.bolt.buttons.down_button.down
* com.wahoofitness.bolt.buttons.down_button.up
* com.wahoofitness.bolt.buttons.down_button.pressed
* com.wahoofitness.bolt.buttons.down_button.long_pressed
* com.wahoofitness.bolt.buttons.power_button.down
* com.wahoofitness.bolt.buttons.power_button.up
* com.wahoofitness.bolt.buttons.power_button.pressed
* com.wahoofitness.bolt.buttons.power_button.long_pressed

## To control the backlight
Backlight is actually just regular android screen brightness, the wahoo app just seems to turn it off when the activity is hidden

## To root the device
* Download supersu zip
* Find the update-binary script in the META_INF folder -- this will explain where each file goes and it’s permissions in the comments near the top. Api level is 22 for android 5.1.
* Do not install or place any supersu-related .apk files in the filesystem. This will create prompts when we need root access, and we don’t want that as you are unable to interact with the prompts without dev tools
* Adb shell mount -o rw,remount /system
* Adb push each file needed and chmod with adb shell. (some files are moved around on the device -- adb shell for this)
* Adb shell mount -o ro,remount /system
* Run /system/xbin/su --install



## To boot into recovery mode
Only method I know right now is to do “adb reboot recovery”. Won’t work if device actually needs recovery. There’s probably a magic button combo.

Thankfully we have fastboot available for recovery purposes.

## Custom recovery possible?
A custom recovery mode would make rooting much simpler. Trouble is, the only interface the device has is it’s special buttons, so we would need to modify something like TWRP to use said buttons.

This is definitely a possibility though.

## Fun stuff:
adb shell am start -a android.intent.action.VIEW -d http://www.youtube.com/ -- starts web browser to youtube