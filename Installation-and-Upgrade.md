## Installing

![ZIP Contents](http://i.imgur.com/fuFTzCG.png)

Copy the files/folders to the root of your SD, depending on your situation:
- Green and Blue for A9LH
- Green and Pink for Menuhax/Browserhax/Any other *hax.

You _MUST_ copy **aurei** (green) folder to the root of your SD.

Starting from ARN 5.0, you don't need firmware.bin anymore.  
To use NTR, you need firmware.bin from [this archive](http://www70.zippyshare.com/v/Fbj6n1vB/file.html).  
Pick the correct folder for your device, and copy it to **aurei** folder.

---

## Upgrading to 5.1.1 from 4.3 or older

1. Follow the Installation section on this page
1. _(Optional)_ If you're upgrading from 3.9 or older, move the contents of `SD:/rei/` to `SD:/aurei/`
1. Remove anything other than "payloads" folder in `SD:/aurei/`
1. _(Optional)_ Rename your `<button>.bin` to `<button>_<name>.bin`, **make sure it's not longer than 13 characters including the ".bin"**. (e.g. y_uncart.bin)
1. _(Optional)_ Rename your `default.bin` to `def_<payloadname>.bin`, **make sure it's not longer than 13 characters including the ".bin"**. (e.g. def_d9.bin)
1. Boot.
1. Reconfigure.

## Upgrading to 5.1.1 from 5.0

1. Follow the Installation section on this page
1. _(Optional)_ Rename your `<button>.bin` to `<button>_<name>.bin`, **make sure it's not longer than 13 characters including the ".bin"**. (e.g. y_uncart.bin)
1. _(Optional)_ Rename your `default.bin` to `def_<payloadname>.bin`, **make sure it's not longer than 13 characters including the ".bin"**. (e.g. def_d9.bin)
1. Boot.

---

## Fixing GBA/DSiWare issues

If you're using a bootmanager (bootctr9, ctrbootmanager9, arm9select, etc.) to load ARN, you won't be able to play GBA/DSiWare games, or certain games that need more RAM on the device (such as Super Smash Bros).

You can disable your boot loader, or you can use the "pathchanger" program, provided for Windows, Linux and Mac OS.
- On Windows just drag the ARN .bin on top of the program, and write the path.
- On the other operating systems you need to use the tool from a terminal (type ./pathchanger, followed by a space and drag the .bin on top of the terminal).

For example, if you have AuReiNand as SD:/randomfolder/ARN.bin, just type: randomfolder/ARN.bin.