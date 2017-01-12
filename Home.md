Welcome! I'll endeavour to give you guidance regarding the code here. I've tried to make it self-explanatory but a high-level design never hurt anyone. Once you know the high-level, dive in :)


## LEDStick_TFT.ino
The glue. Sort out your hardware here, get your configuration, instantiate your effects.

## *EffectSetup.cpp/h
These provide per-effect configuration based on the hardware available. Currently assuming a TFT and may offer a preview on the stick if appropriate. If you were to change how to configure an effect, this is what you'd replace (eg  configuration by Bluetooth/pixie dust)

## *Effect.cpp/h
This is effect code. Should know only about the LED Stick hardware, using LEDStick as the interface to the stick. Generate more of these and make more effects. Use the EffectSetup to generate the parameters then pass the parameters here.

## PaintingStateMaching.cpp/h
When you're painting, this is what controls what happens. Currently it assumes input via the screen or a trigger on pin 10. When you first start painting, it is in 'Waiting' mode. The effect states are set in 'PaintinsgState.h':
  * Waiting - first state. We're waiting for something to tell us to start painting. Turn off LCDs/TFTs/LEDs and get into polace.
  * Painting - we're painting ;) 
  * Stopped Painting - everything turned off so you can get out of shot.
  * Exit - back to the menu.
