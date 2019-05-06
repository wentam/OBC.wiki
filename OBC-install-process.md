Currently root is not required

TODO: use BCL

1.  [Connect with adb shell](https://github.com/wentam/OBC/wiki/How-to-connect-with-ADB-shell)
2. [[optional, but strongly recommended] Create some recovery images and learn how to use them if things go wrong](https://github.com/wentam/OBC/wiki/Creating-and-using-recovery-images)
3. adb install [obc apk file]
4. set OBC/BCL as home activity:


    adb shell cmd package set-home-activity "package/activity"
    adb shell reboot

