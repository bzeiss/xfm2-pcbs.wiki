**Work in Progress, do not use yet. The power circuit needs a redesign.**

***


_Please read the [disclaimer](https://github.com/bzeiss/xfm2-pcbs/wiki) before consdering to use this._

This PCB is designed to offer most of the functionality that the device offers, e.g. control voltage, and it adds some additional functionality like the following:
- Midi out and midi thru. Midi thru is realized through the circuit, not through the FOGA as XFM2, unlike XVA1, does not have a midi thru pin. Midi out and midi thru are going through schmitt-trigger for a clean signal.
- LEDs for midi in, midi out, led audio, led clip. Midi in and midi out LEDs are realized through the circuit, not through the FPGA pins.
- Doepfer A100 connector
- Control voltage that is regulated down to 3.3V for the Cmod A7 via the MCP6004 op-amp. The A100 connector must be used in order for the control voltage pins to work.
- The board uses the H11L1 opto-coupler instead of the 4N36 of the original circuit. In some occasions, I have experienced hanging notes with the 4N36. The signal seems to be more clean through a schmitt-trigger.
- Buffers and logic level conversion for 3.3v and 5v TX/RX UART breakout pins
- On-board USB-to-UART IC with a USB-C connector for serial usage when the A100 connector is used (you must not use the fpga micro-usb connector in this case)

### Images

<p float="left">
  <img src="https://user-images.githubusercontent.com/884834/157094397-b1eb91b8-6644-45a2-814e-6a23832ef2fb.jpg" width="850">
</p>

### Important notes
* The board uses a Cypress USB-to-UART IC as the FT232 chips are hard to source. While it generally works perfectly fine, there is the downside to it that the newer Excel sheets from futur3soundz explicitly make use of the FT232 and not serial in general. So the newer XVA1 Excel sheets do not work with this board and an older version of the Excel sheet has to be used.
* I recently discovered that the older Excel sheets do not work anymore at all on my machine. I suspect this happened either due to my update to Windows 11 or some necessary feature has been removed from Office 365. I currently have no solution to make the Excel sheets run again. They may work fine with Windows 10 or some older Excel versions, I do not know yet. In any case, the XFM2 and XVA1 ctrl panel found on Github can still be used.
* Please never connect any of the power connectors (barrel jack or A100 connector) at the same time as the Micro-USB connector of the CMOD A7. This is pointer all over the CMOD A6 manual. I haven't tried this and don't intend to try it. On the other hand, connecting power through the barrel jack and the A100 at the same time should be safe. The circuit has been designed with this possibility in mind. I suggest not to do it anyway though.

### Schematic, Layout and Gerbers

v1.34 is done, tested and works pretty well, but has one or two quirks that I still want to fix. I have ordered v1.40 with JLCPCB assembly files (as far as it is possible for them). If this one works well, I'll add the build instructions.

### Bill of Materials
### Build instructions
### Where can I get this?