## Passthrough Menu

The CANBADGER V2 offers two passthrough options:
* SocketCAN (USB to CAN)
* USB-KKL (USB to K-LINE/LIN)

### **IMPORTANT**
**In order to use these functions, both J2 and J3 solder jumpers must be open. They can be located to the left of the SD slot on the top of the PCB.**


SocketCAN does not require any drivers as it is FTDI based, but the following command must be used in order to use it: *command here*.

The USB-KKL function requires the FTDI driver in Windows. It has been tested to be stable up to 50KB/s, but it might be capable of higher speeds.