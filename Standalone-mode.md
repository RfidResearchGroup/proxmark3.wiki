# Introduction

The most curious concept of Proxmark3 is standalone mode.

If you can power your device from battery, you can run small modules from the PM3 itself, without needing a computer running the PM3 client.

These modules are usually limited to a single function, eg: "read and emulate a Legic Prime RFID tag".  This also means the user interface is limited to the LEDs and the button:

| LEDS             | BUTTON PRESS                    |
|------------------|---------------------------------|
| 4 leds (A,B,C,D) | short, long or multiple (twice) |

All standalone modes use this differently, and it is hard to figure out what is what.  Looking at the source code for each mode generally helps!

**To enter the currently flashed standalone mode, press and hold the button until the LEDs play a short animation.**

**Warning:** all standalone modes that target generic PM3 devices will lose data on power loss (or if the battery goes flat).  Standalone modes that take advantage of RDV4-specific features can overcome this by storing data to flash.

## Supported standalone modes

For any iceman based repo the current most popular public standalone modes is quite easy to compile and install.

In this repo its even easier than before. The default standalone mode is `LF_SAMYRUN`.

Table of built-in standalone modes:

| Module     | Description  | Author | Device target |
|----------------|---------------|--------|-----------|
| [LF_EM4100EMUL][]  | Simulate predefined EM4100 tags | Artyom Gnatyuk |All|
| [LF_EM4100RSWB][]  | Read/simulate/brute/clone EM4100 tags | Monster1024 |All|
| [LF_EM4100RSWW][]  | Read/write/clone/validate/wipe EM4100 tags | Łukasz "zabszk" Jurczyk |All|
| [LF_EM4100RWC][]   | Read/simulate/clone EM4100 tags | Artyom Gnatyuk |All|
| [LF_HIDBRUTE][]    | HID corporate 1000 bruteforce | Federico dotta & Maurizio Agazzini |All|
| [LF_HIDFCBRUTE][]  | HID Facility Code bruteforce | ss23|RDV4|
| [LF_ICEHID][]      | LF HID / IOprox / AWID / EM4100 collector to flashmem | Iceman1001 |RDV4|
| [LF_MULTIHID][]    | LF HID 26 Bit (H1031) multi simulator | Shain Lakin |All|
| [LF_NEDAP_SIM][]   | LF Nedap ID simple simulator | Benjamin `gentilkiwi` DELPY |All|
| [LF_NEXID][]       | Nexwatch credentials detection mode | jrjgjk & Zolorah |RDV4|
| [LF_PROXBRUTE][]   | HID ProxII bruteforce | Brad Antoniewicz |All|
| [LF_PROX2BRUTE][]  | HID ProxII bruteforce v2 | Yann Gascuel |All|
| [LF_SAMYRUN][]     | HID26 read/clone/sim | Samy Kamkar |All|
| [LF_SKELETON][]    | Standalone mode skeleton | Iceman1001 |All|
| [LF_THAREXDE][]    | LF EM4x50 simulator/read standalone mode | tharexde |RDV4|
| [HF_14ASNIFF][]    | HF 14a sniff to flashmem | Michael Farrell |RDV4|
| [HF_14BSNIFF][]    | HF 14b sniff to flashmem | Jacopo Jannone |All|
| [HF_15SNIFF][]     | HF 15693 sniff to flashmem | Nathan Glaser |RDV4|
| [HF_AVEFUL][]      | MIFARE Ultralight read/simulation | Ave Ozkal |All|
| [HF_BOG][]         | HF 14a sniff ULC/ULEV1/NTAG auth to flashmem | Bogito |RDV4|
| [HF_CARDHOPPER][]  | Relay 14a protocols over long distances (w/ IP backbone) | Sam Haskins |RDV4|
| [HF_COLIN][]       | MIFARE ultra fast sniff/sim/clone to flashmem | Colin Brigato |RDV4|
| [HF_CRAFTBYTE][]   | UID stealer - Emulates scanned 14a UID  | Anze Jensterle |All|
| [HF_ICECLASS][]    | iCLASS 4-1 mode  sim/read & dump/loclass/glitch & config to flashmem | Iceman1001 |RDV4|
| [HF_LEGIC][]       | Read/simulate Legic Prime tags (RDV4: + save to flashmem) | Stefanie Hofmann & Uli Heilmeier |All / RDV4 *|
| [HF_LEGICSIM][]    | Simulate Legic Prime tags | Uli Heilmeier |RDV4|
| [HF_MATTYRUN][]    | MIFARE sniff/clone | Matías A. Ré Medina |All|
| [HF_MFCSIM][]      | MIFARE Classic simulate | Ray Lee |RDV4|
| [HF_MSDSAL][]      | **(default)** Read and emulate MSD Visa cards | Salvador Mendoza |All|
| [HF_REBLAY][]      | 14A relay over BT | Salvador Mendoza |All|
| [HF_ST25_TEAROFF][] | Performs TEAROFF attacks against ST25TB Counter blocks | SecLabz |All / RDV4 *|
| [HF_TCPRST][]      | IKEA Rothult ST25TA, Standalone Master Key Dump/Emulation | Nick Draffen |All|
| [HF_TMUDFORD][]    | Read and emulate ISO15693 card UID | Tim Mudford |All|
| [HF_UNISNIFF][]    | Multimode HF sniffer with optional flashmem & runtime select | Hazardousvoltage |All|
| [HF_YOUNG][]       | MIFARE sniff/simulation | Craig Young |All|
| [DANKARMULTI][]    | Load multiple standalone modes | Daniel Karling |All|

[LF_SKELETON]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/lf_skeleton.c
[LF_EM4100EMUL]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/lf_em4100emul.c
[LF_EM4100RSWB]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/lf_em4100rswb.c
[LF_EM4100RSWW]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/lf_em4100rsww.c
[LF_EM4100RWC]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/lf_em4100rwc.c
[LF_HIDBRUTE]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/lf_hidbrute.c
[LF_HIDFCBRUTE]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/lf_hidfcbrute.c
[LF_MULTIHID]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/lf_multihid.c
[LF_NEDAP_SIM]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/lf_nedap_sim.c
[LF_NEXID]:  https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/lf_nexid.c
[LF_ICEHID]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/lf_icehid.c
[LF_PROXBRUTE]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/lf_proxbrute.c
[LF_PROX2BRUTE]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/lf_prox2brute.c
[LF_SAMYRUN]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/lf_samyrun.c
[LF_THAREXDE]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/lf_tharexde.c
[HF_14ASNIFF]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_14asniff.c
[HF_14BSNIFF]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_14bsniff.c
[HF_15SNIFF]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_15sniff.c
[HF_AVEFUL]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_aveful.c
[HF_BOG]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_bog.c
[HF_CARDHOPPER]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_cardhopper.c
[HF_COLIN]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_colin.c
[HF_CRAFTBYTE]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_craftbyte.c
[HF_ICECLASS]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_iceclass.c
[HF_LEGIC]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_legic.c
[HF_LEGICSIM]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_legicsim.c
[HF_MATTYRUN]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_mattyrun.c
[HF_MFCSIM]:  https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_mfcsim.c
[HF_MSDSAL]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_msdsal.c
[HF_REBLAY]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_reblay.c
[HF_ST25_TEAROFF]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_st25_tearoff.c
[HF_TCPRST]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_tcprst.c
[HF_TMUDFORD]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_tmudford.c
[HF_UNISNIFF]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_unisniff.c
[HF_YOUNG]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/hf_young.c
[DANKARMULTI]: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/dankarmulti.c

**Warning:** some standalone modes takes advantage of RDV4 specific features, which may not work on non-RDV4 devices. You will most likely need to read the source code to understand what is supported.

## Installing a different standalone module

The standalone module can be switched in the file `Makefile.platform`. Only one standalone module can be chosen at a time.

1. Copy `Makefile.platform.sample` to `Makefile.platform`

2. Edit the `STANDALONE` variable inside `Makefile.platform`. You need to uncomment it and chose a standalone mode.  For example:

   ```Makefile
   PLATFORM=PM3RDV4
   #PLATFORM_EXTRAS=BTADDON
   STANDALONE=LF_EM4100RWC
   ```

After changing your standalone mode, _don't forget to build and flash the code to the Proxmark3_:

1. `make clean`
2. `make -j`
3. `./pm3-flash-fullimage`

## Writing your own

See: https://github.com/RfidResearchGroup/proxmark3/blob/master/armsrc/Standalone/readme.md

# Additional information

Some members of our community have produced text and video walk-throughs of these modules:

* [@Hacker warehouse](https://twitter.com/hackerwarehouse) did a nice [video on youtube](https://www.youtube.com/watch?v=W22juSqhJSA).
* Troy also has a nice [image of the leds for LF_SAMYRUN](https://twitter.com/waveguyd/status/1051546698500067328).
* [TinkerSec](https://twitter.com/TinkerSec) [blogged about HID Prox badge cloning](https://www.tinker.sh/badge-cloning-clone-hid-prox-with-proxmark3-rvd4/).
* [quentynblog](https://twitter.com/quentynblog) made [a video about the HF_TCPRST (IKEA Rothult) standalone module](https://www.youtube.com/watch?v=Q08qhJ3TOM8).
