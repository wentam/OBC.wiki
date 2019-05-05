* Download supersu zip
* Find the update-binary script in the META_INF folder -- this will explain where each file goes and it’s permissions in the comments near the top. Api level is 22 for android 5.1.
* Do not install or place any supersu-related .apk files in the filesystem. This will create prompts when we need root access, and we don’t want that as you are unable to interact with the prompts without dev tools
* Adb shell mount -o rw,remount /system
* Adb push each file needed and chmod with adb shell. (some files are moved around on the device -- adb shell for this)
* Adb shell mount -o ro,remount /system
* Run /system/xbin/su --install