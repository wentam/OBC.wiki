We want to eventually make OBC more cross-platform, thus we should only use the com.wahoofitness.bolt package when we need to.

We may eventually be able to replace some of this without rooting and potentially some native code, but without vendor keys it will always be somewhat necessary.

We can shutdown the device by broadcasting an intent:

`Intent intent = new Intent("com.wahoofitness.bolt.system.shutdown");
sendBroadcast(intent);`

We can listen with a BroadcastReceiver for these key press actions:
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

To set LEDS, I'm seeing the following actions:
* com.wahoofitness.bolt.led.set_all_led_pattern:                                                                                   
* com.wahoofitness.bolt.led.set_top_led_pattern:                                                                                   
* com.wahoofitness.bolt.led.set_left_led_pattern: 

They have extras to define the leds, dumpsys gives me: 

`extras: Bundle[mParcelledData.dataSize=104]`