_Please read the [disclaimer](https://github.com/bzeiss/xfm2-pcbs/wiki) and the section "important notes" before consdering to use this._

This DIY PCB is designed to offer most of the functionality that the device offers, e.g. control voltage, and it adds some additional functionality like the following:
- Midi out and midi thru. Midi thru is realized through the circuit, not through the FOGA as XFM2, unlike XVA1, does not have a midi thru pin. Midi out and midi thru are going through schmitt-trigger for a clean signal.
- LEDs for midi in, midi out, led audio, led clip. Midi in and midi out LEDs are realized through the circuit, not through the FPGA pins.
- Doepfer A100 connector
- Control voltage that is regulated down to 3.3V for the Cmod A7 via the MCP6004 op-amp. The A100 connector must be used in order for the control voltage pins to work.
- The board uses the H11L1 opto-coupler instead of the 4N36 of the original circuit. In some occasions, I have experienced hanging notes with the 4N36. The signal seems to be more clean through a schmitt-trigger.
- Buffers and logic level conversion for 3.3v and 5v TX/RX UART breakout pins
- On-board USB-to-UART IC with a USB-C connector for serial usage when the A100 connector is used (you must not use the fpga micro-usb connector in this case)

### Images

<p float="left">
  <img src="https://user-images.githubusercontent.com/884834/163728707-c59433f2-6e4c-4f86-a8f0-57bd8fcbe02b.jpg" width="850">
  <img src="https://user-images.githubusercontent.com/884834/163728710-372525a5-35b9-494d-81f0-3a349bc6c7ea.jpg" width="850">
</p>

### Important notes

The following notes are important to avoid misunderstandings and wrong expectations. So please read them carefully.

* The board uses a Cypress USB-to-UART IC as the FT232 chips are (currently) hard to source. While it generally works perfectly fine, there is the downside to it that the newer Excel sheets from futur3soundz explicitly make use of the FT232 and not serial in general. So the newer XVA1 Excel sheets do not work with this board through the USB-C connector and an older version of the Excel sheet has to be used. The usual Excel sheets can be used if the board is connected and powered through the CMOD A7 connector instead of the external power supply.
* I recently discovered that the older Excel sheets do not work anymore at all on my Windows 11 machine. I suspect this happened either due to my update to Windows 11 or some necessary feature has been removed from Office 365. I currently have no solution to make the Excel sheets run again. They may work fine with Windows 10 or some older Excel versions, I do not know yet. In any case, the XFM2 and XVA1 ctrlr panel found on Github can still be used through midi.
* Please never connect any of the power connectors (barrel jack or A100 connector) at the same time as the Micro-USB connector of the CMOD A7. This is pointer all over the CMOD A7 manual. I haven't tried this and don't intend to try it. On the other hand, connecting power through the barrel jack and the A100 at the same time should be safe. The circuit has been designed with this possibility in mind. I suggest not to do it anyway though.
* The PCB does not have built-in thermal management of the smd power regulators through a copper area or similar. As a result, the LM1117 power regulators can run hot depending on the input voltage. I strongly recommend putting small heatsinks on them (see images). Especially, when running the board through the A100 connector using 12V, the regulators will run hot. Also, they may become unstable if they draw too much current through the breakout pins. This also depends a lot on the thermal behavior of the exact lm1117 ic's in use. The regulators I chose for the preassembled jlcpcb boards seem to be, unfortunately, less tolerant to heat that the texas instruments ic's that I have used for the manual assembly. However, with a heatsink on top of the regulators, I have successfully tested powering the board through the 12V A100 connector for more than 24 hours without additional current draw through the breakout pins. If you plan to use the breakout pins to power external displays or similar, be sure to take extra care understanding your current draw, the voltages and test carefully how the board behaves. When in doubt, I suggest to avoid drawing extra current from the xfm2-extended pcb.

### Schematic, Layout and Gerbers

* [Schematic](https://github.com/bzeiss/xfm2-pcbs/raw/main/extended/pdf/XFM2-extended-schematic.pdf)
* [PCB Layout](https://github.com/bzeiss/xfm2-pcbs/raw/main/extended/pdf/XFM2-extended-board-layout.pdf)
* [Gerber](https://github.com/bzeiss/xfm2-pcbs/raw/main/extended/gerber/xfm2_xva1_extended_board_v1.40.zip)

### Bill of Materials
### Build instructions
### Where can I get this?