# Introduction
The most curious concept of Proxmark3 is the standalone mode functionalities.

With a battery power option, your device can enter custom standalone function.  This means no need for the full Proxmark3 client.  The standalone mode is usually limited to a certain function, like the developer wanted it. 
This also means the user interaction with the device is

| LEDS             | BUTTONPRESS                   |
|------------------|--------------------------	|
| 4 leds (A,B,C,D) | short, long or multiple (twice) 	|

All standalone modes uses this differently and is hard to find out what is what.  

You can implement your own mode or you can use others already implemented modes.

For any iceman based repo the current most popular public standalone modes is quite easy to compile and install.
In this repo its even easier than before.  The default standalone mode is HF_MSDSAL.

## Built in support
The following standalone modes is built in this repo.


| STANDALONE     | DESCRIPTION  | AUTHOR | RDV4 only |
|----------------|---------------|--------|-----------|
| LF_SKELETON    | Standalone mode skeleton | Iceman1001 ||
| LF_EM4100EMUL  | Simulate predefined EM4100 tags | Artyom Gnatyuk ||
| LF_EM4100RSWB  | Read/simulate/brute/clone EM4100 tags| Monster1024 ||
| LF_EM4100RWC   | Read/simulate/clone EM4100 tags| Artyom Gnatyuk ||
| LF_HIDBRUTE    | HID corporate 1000 bruteforce | Federico dotta & Maurizio Agazzini ||
| LF_ICEHID      | LF HID / IOprox / AWID / EM4100 collector to flashmem | Iceman1001 |x|
| LF_PROXBRUTE   | HID ProxII bruteforce | Brad Antoniewicz ||
| LF_SAMYRUN     | HID26 read/clone/sim | Samy Kamkar||
| HF_14ASNIFF    | HF 14a sniff with to flashmem | Michael Farrell |x|
| HF_AVEFUL      | MIFARE Ultralight read/simulation | Ave Ozkal ||
| HF_BOG         | HF 14a sniff with ULC/ULEV1/NTAG auth to flashmem | Bogito |x|
| HF_COLIN       | MIFARE ultra fast sniff/sim/clone to flashmem | Colin Brigato |x|
| HF_ICECLASS    | iCLASS 4-1 mode  sim/read & dump/loclass/glitch & config to flashmem | Iceman1001 |x|
| HF_LEGIC       | Read/simulate Legic Prime tags to flashmem | Stefanie Hofmann & Uli Heilmeier |PARTIAL|
| HF_MATTYRUN    | MIFARE sniff/clone | Matías A. Ré Medina ||
| HF_MSDSAL (def)| Read and emulate MSD Visa cards | Salvador Mendoza ||
| HF_YOUNG       | MIFARE sniff/simulation | Craig Young ||

_* take notice, that some standalone modes takes advantage of RDV4 specific features which may or may not allow for a generic non-rdv4 device to use the mode. You will most likely read the source code to understand what is supported._

## Documentation

Some community efforts has been done to document these.

Hacker warehouse did a nice [video on youtube](https://www.youtube.com/watch?v=W22juSqhJSA).

Troy also has a nice [image of the leds for LF SAMY_RUN](https://twitter.com/waveguyd/status/1051546698500067328).

A forum user [detailed some modes](http://www.proxmark.org/forum/viewtopic.php?pid=9438#p9438).

The user Tinker wrote a [blogpost about badge cloning by Tinker](https://www.tinker.sh/badge-cloning-clone-hid-prox-with-proxmark3-rvd4/).

## Development

If you want to write and implement your own standalone mode,  the best starting point is to read and understand the [readme document found here](https://github.com/RfidResearchGroup/proxmark3/tree/master/armsrc/Standalone/readme.md).