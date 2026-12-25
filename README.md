# yb-boy

A small lab instrument I built for the ytterbium optical clock experiment at MIT:
a **temperature and residual-amplitude-modulation (RAM) lock** for an electro-optic modulator,
with its own screen, keypad and menus, running on an Adafruit Feather M4 Express.

<p align="center">
<img src="imgs/code/IMG_0987.jpeg" alt="Yb Boy main screen" height="320"/>
<img src="imgs/IMG_0801.jpeg" alt="Yb Boy device" height="320"/>
<img src="imgs/SWXQ1154.JPG" alt="Yb Boy back side" height="320"/>
</p>

## Highlights

- **Two control modes:** a temperature lock that runs by default, and a RAM lock that reuses the
  same controller with the optical error signal as input. If the RAM lock drifts too far from
  the temperature setpoint, it falls back to temperature control automatically.
- **Self-contained UI:** ST7735 colour LCD, matrix keypad, menu system and live graphs, so
  setpoints and gains are changed at the bench without a computer.
- **Lean firmware:** a bit-packed graph buffer and a free-memory monitor keep the menus,
  graphs and control loop within the microcontroller's RAM.
- **Hand-off switch:** a hardware pin that releases all locks so another system can take over.

More documentation is in the [wiki](https://github.com/emv-dev/yb-boy/wiki). Code structure:

<img src="imgs/code/controller_classes.png" alt="Controller class diagram" width="520"/>

## Build

Arduino IDE or `arduino-cli` with the Adafruit SAMD core and the `Adafruit GFX`,
`Adafruit ST7735`, `Adafruit SPIFlash` and `Keypad` libraries. The entry point is
`M4tempController.ino`; pin assignments are at the top of that file and in `input.h`.

## Intended usage

This device was intended to serve as temperature and RAM compensation box for our sensitive clock apparatus. It works on 3.3V Analog "Logic". You need to add shifters and circuits to make it drive other systems or voltage ranges.

### Temperature Lock Mode
The temperature lock runs by default, and will automatically switch to temperature lock mode if the RAM lock for some reason strays too far from the temperature set point. That deviation is defined in the code, and I believe it is something like 5 degrees celsius?

For us this was necessary to keep the EOM in the ballpark of the stable region whenever we didn't have the clock laser on, and hence no error signal for our RAM Lock.

If you want to just temperature control an object, you can use just the default mode and never attempt to run the RAM lock mode.

The parameters can be found in the "temperatureController.h" file.

### RAM Lock Mode
When the RAM error signal is fed into the Yb-Boy one can also then just reuse the TemperatureLock mode logic, and just change the error signal input. That's what's done.

It needs to only be activated in the "Settings" Menu. If the RAM lock falls out of lock for whatever reason there is a safety trigger that will fall back to temperature control mode when the temperature deviates too much.

I believe that part of the code is stored in "eomController.h".

### SWITCHPIN
For either stability concerns, or for upgrading the Yb-Boy, perhaps it is undesireable to ramp down the system you are controlling, the SWITCHPIN feature turns off all the locks, and so lets some other system control the temperature of your system.

You need to focus on the wiring management of this mode.
