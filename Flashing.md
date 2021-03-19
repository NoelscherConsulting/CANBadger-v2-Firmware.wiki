# Flashing The CANBadger Firmware

Flashing firmware on the CANBadger can be done via two ways.

* using JTAG/SWD
* using the FTDI USB-port

This article will focus on flashing the firmware via FTDI.

## Requirements

* Computer running Windows 7 or newer
* CANBadger v2 Rev.A or newer
* Mini-USB cable
* FlashMagic (version 10.90.4893)
* the firmware as a .hex file

## Flashing

Connect to the CANBadger via USB.
The FTDI port is located on the bottom of the CANBadger, beneath the SD-slot.
```
Important: To activate the flash mode, connect the PINs Buttons 3 and Buttons 5 when plugging in the USB cable as shown below.
```

![FLashMode](img/connect_flashmode.jpeg)


Start FlashMagic and open the firmwares .hex file. Setup everything as shown in the image below.  
The CANBadger will show up as a COM-port in Windows. Use the Device Manager to determine the COM-Port number of your CANBadger and enter it in FlashMagic.

![FlashMagic Setup](img/flashmagic_cb_config.png)

Press "Start" to flash the firmware onto the CANBadger. When the process is complete, FlashMagic will show "Finished" status in the lower left status bar.