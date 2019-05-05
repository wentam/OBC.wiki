The device runs the fastboot bootloader. It is locked from factory, but if we unlock we can use recovery images!

## Decide what partitions we want to back up
$ cat /proc/mounts will list partitions and their mount points. You will need the partition full filepaths (probably /dev/block/platform/mtk-msdc.0/by-name/something)
We should back up at least system, boot, recovery, and nvdata. Probably userdata as well. I just did every single partition on the device myself.

## Make recovery image for every partition we want to back up:
* adb pull [block device path] [partition-name].img
* repeat for every partition you want to back up

## Back up any data you want to keep:
* Rides
* Settings

## [Unlock the bootloader so we can actually use the recovery images](https://github.com/wentam/OBC/wiki/Unlocking-the-bootloader)

## To restore a recovery image:
* Boot into fastboot same as before (down button and power button)
* With the device plugged into usb, run “fastboot flash:raw [partition] [img]”
* Run fastboot continue when done to continue booting