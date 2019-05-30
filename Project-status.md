## Proxmark3 RDV4
This is a fork of _iceman fork_ of the Proxmark3 project, mainly focused to bring new support for the latest revision 4 of Proxmark3 device from Rfid Research Group (RRG), designed by Proxgrind.

### Iceman is currently in the process of software improvements:

* <strike>Looking at getting the FPC communications working with BLE/Battery Addon.</strike> _Successful_
* Looking at getting the device to communicate with sim module in a standalone mode. 
* Looking at oversampling the ADC to get 10bit resolution by removing quantization effects. _Successful_
* <strike>Looking at adding NDEF protocol parser.</strike>  _Successful_
* Improving the LF signal demodulation.
* Adding support for FeliCa.
* <strike>Improving Mifare Classic key recovery with using device onboard flash memory.</strike> _Successful_
* Improving iClass key recovery with using device onboard flash memory.
* Improving LF HITAG2 code to use ADC path
* Implement HITAG2 known attacks

### Further ideas like
* Emulating a smart card with sim module 
* Project Walrus support
* Improving ISO14443a Anticollision - Select multiple tags
* Improving ISO14443a Anticollision - fuzzing  _started not verified finished_
* Implement a spiFFS - filesystem

### Further hardware improvements like
* <strike>BL / Battery addon </strike>
* <strike>Better LF antennas </strike> 
* Long range antennas



