# CANBadger Settings

The CANBadger will try to load provided settings at startup. This article will detail the format of the settings, how the CANBadger tries to load settings and how you can provide custom settings to your CANBadger.

## Format
A CANBadger settings file is a simple .txt, containing a key-value-pair in each line. The settings include the CANBadgers ID, with which it will advertise itself over Ethernet. They also include the speeds for CAN and KLINE interfaces and many boolean values the CANBadger uses internally.
The CANBadger will create default settings on the SD when there are none provided. This allows you to get the default settings file from the SD and edit it to provide custom settings.

## Loading Settings
On startup, the CANBadger will search for valid settings according to the following decision tree.

![Settings Decicions](img/SettingsCB.png)


