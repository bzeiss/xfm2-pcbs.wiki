**Work in Progress**

_Please read the [disclaimer](https://github.com/bzeiss/xfm2-pcbs/wiki) before consdering to use this._

This PCB is designed to offer most of the functionality that the device offers, e.g. control voltage, and it adds some additional functionality like the following:
- midi out and midi thru. Midi thru is realized through the circuit, not through the fpga as xfm2, unlike xva1, does not have a midi thru pin. Midi out and midi through are going through schmitt-trigger for a clean signal.
- LEDs for midi in, midi out, led audio, led clip. midi in and midi out leds are realized through the circuit, not through the fpga pins.
- Doepfer A100 connector
- Control voltage that is regulated down to 3.3V for the Cmod A7 via the MCP6004 opamp. The A100 connector must be used in order for the control voltage pins to work.
- The board uses the H11L1 opto-coupler instead of the 4N36 of the original circuit. In some occasions, I have experienced hanging notes with the 4N36. The signal seems to be more clean through a schmitt-trigger.
- buffers and logic level conversion for 3.3v and 5v tx/rx uart breakout pins
- on-board usb-to-uart IC with a usb-c connector for serial usage when the A100 connector is used (you must not use the fpga micro-usb connector in this case)

### Images

<p float="left">
  <img src="https://user-images.githubusercontent.com/884834/140623214-df9f1d61-81f2-4ecd-aec4-3d3586261ad3.jpg" width="750">
  <img src="https://user-images.githubusercontent.com/884834/140623217-1e14e422-044b-43ac-a0f1-fd17ef3c7a8a.jpg" width="750">
</p>

### Schematic, Layout and Gerbers

v1.34 is done, tested and works pretty well, but has one or two quirks that I still want to fix. I have ordered v1.40 with JLCPCB assembly files (as far as it is possible for them). If this one works well, I'll add the build instructions.

### Bill of Materials
### Build instructions
### Where can I get this?