# Proxmark3 client for Android
Rdv4.0 has support for an extra serial like serial2bluetooth via the FPC connector. One important step is to have the proxmark3 client compiled for android. Many has tried (proxdroid) and other choose to build a app and replace the pm3 client (project walrus). The [offical proxmark3 wiki](https://github.com/Proxmark/proxmark3/wiki/android) has a great page about different ports.
We also recommend reading [proxmark forum - android section](http://www.proxmark.org/forum/viewforum.php?id=38)

Luckily for us, **@bogito** has success in doing this by using termux.  

Another user also did this and tells an even more detailed story, read more [Termux / Android notes](https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/termux_notes.md)

***

Follow these steps to compile in termux:

## steps 
- Under a debian-based Linux system:
    + git clone https://github.com/h4waii/termux-packages.git
    + cd termux-packages
    + Run ./scripts/setup-ubuntu.sh to install required packages and setup the /data/ folder
    + Run ./scripts/setup-android-sdk.sh to install the Android SDK and NDK at $HOME/lib/android-{sdk,ndk}
    + Run ./build-package.sh ncurses to build the ncurses package
    + Copy ./debs/ncurses_6.1.20180203_aarch64.deb to the storage of the Android device
- Install termux in Android device from google play
- Under termux:
    + apt update
    + apt upgrade
    + pkg install make, clang, clang++, readline-dev, libclang-dev, libc++, git
    + dpkg -i ncurses_6.1.20180203_aarch64.deb
    + git clone https://github.com/RfidResearchGroup/proxmark3.git
    + cd proxmark3
    + edit ./client/Makefile and append "-fPIC" in the CFLAGS variable (line 30)
    + make clean && make client