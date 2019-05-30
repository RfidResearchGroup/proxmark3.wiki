## Add-on manual.
[Bluetooth / battery add-on "blue shark" manual](https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/bt_manual_v10.md)

### FEATURES 

* Built-in Bluetooth 2.0 with EDR Bluetooth module, default baud rate **115200**.
* Additional heat dissipating fins can significantly reduce the temperature when the HF antenna keep on for a long time.
* Complete lithium charging management system, seamless switching power supply. Full overcharge and overdischarge protection.
* Bluetooth has an independent power switch that can be turned on or off.
* It's compact and easy to carry. The clamp structure is easy to install and replace.

Easily connect to Bluetooth mobile phone, portable computer, etc. Without USB cable and complicated ROOT and Driver settings.

built-in battery can support stand along mode, off-line sniffing, off-line reading&simulation, etc. And the temperature of the device is stable.


### Parameters

1. Battery capacity:  **400 mAh**
2. Standby time:
   * **3.5h** @ standby
   * **2.9h** @ LF-on
   * **50min** @ HF-on;
3. Charging Current: **200mA** (Plug in USB Default Charging)
4. Charging time: **2.5h**
5. Bluetooth power: **4dBm**, -85 dBm@2Mbps
6. Bluetooth distance: **6m** (depending on the environment and device orientation)
7. Size and weight: **54.4mm** * **29.4mm** * **13.5mm**  **24g**

### Default settings
1. 115200 8-n-1
2. Name:  **PM3_RDV4.0**
3. Pin: **1234**

### Compile firmware / client with FPC support 
The easiest way is to 
1. Rename the sample file:  Makefile.platform.sample  ->   Makefile.platform
2. Edit this file,  uncomment this line #PLATFORM_EXTRAS=BTADDON
3. Recompile project,  but first you must run make clean.
   * make clean; clear; make
4. Flash firmware
5. Run client with the serial port you got from your BT device on your laptop etc.

You can have both USB cable connect and BT active at the same time and connect to either serial port.
You can also switch serial port from inside the proxmark3 client using the new command **hw connect**

Windows
hw connect com9

*nix
hw connect /dev/ttyUSB0

OSX
hw connect xxxxxxxx

