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

I'm not sure if long_pressed triggers for buttons other than power

To set LEDS, I'm seeing the following actions:
* com.wahoofitness.bolt.led.set_all_led_pattern:                                                                                   
* com.wahoofitness.bolt.led.set_top_led_pattern:                                                                                   
* com.wahoofitness.bolt.led.set_left_led_pattern: 

logged the extras with the shutdown yellow pattern:

    D/OBC     ( 3788): got action: com.wahoofitness.bolt.led.set_top_led_pattern
    D/OBC     ( 3788): got extra key: pattern
    D/OBC     ( 3788): got extra value: T0#6640FF00 T1#0 T2#6640FF00 T3#0 T4#6640FF00 T5#0 T6#6640FF00 S#250 T0#0 T1#6640FF00 T2#0 T3#6640FF00 T4#0 T5#6640FF00 T6#0 S#250 T0#0 T1#0 T2#0 T3#0 T4#0 S#1 REPEAT

Doing the following I can control the LEDS:

    Intent i = new Intent("com.wahoofitness.bolt.led.set_top_led_pattern");
    i.putExtra("pattern", "T6#FFFF0000 S#50 T6#FFAA0000 S#50 T6#FF880000 S#50 T6#FF550000 S#50 T6#FF220000 S#50 REPEAT");
    sendBroadcast(i);

* T0-T6 are the individual LEDS. The number following is the color in the format #AARRGGBB.
* S#250 sleep for 250 milliseconds
* REPEAT at the end causes the entire sequence to repeat indefinitely

Smooth LED animations are possible here.