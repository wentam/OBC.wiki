**To be organized, here's some copypasta:**

The elemnt bolt runs android 5.1. It’s basically a smartphone with a very small form-factor, no phone radio, a simple monochrome display, and hardware dedicated to the task of being a bike computer.

## Known hardware:
* Wifi/bluetooth radio radio (bluetooth smart supported)
* GPS (noticeably faster and more accurate than typical phone GPS)


 Androidscreencast for remote control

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