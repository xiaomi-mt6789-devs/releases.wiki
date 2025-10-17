## Requirements

* A computer with recent Android Platform Tools installed (33.0.3 or newer)
* A Redmi Pad (yunluo) with **an unlocked bootloader**
* Firmware required by your ROM (#Firmware)

### Notes

* Lineage Recovery is the **ONLY SUPPORTED** recovery
* Custom kernels are **NOT SUPPORTED**

### Firmware

You need to install at MIUI V14.0.2.0.TLYMIXM (Global) firmware before installing the ROM. Latest tested version was `OS 1.0.4.0 ULYMIXM`

### Booting the recovery

* Reboot your tablet into **bootloader fastboot** mode (using `Volume Down` Key or `adb reboot bootloader`)
* Flash the provided `boot` image using `fastboot flash boot boot.img`
* Flash the provided `vendor_boot` image using `fastboot flash vendor_boot vendor_boot.img`
* Reboot your tablet using `fastboot reboot` and hold the `Volume Up` until you see the recovery screen
  * **DON'T USE `fastboot reboot recovery`, it *CAN* result in a brick if there's a problem booting the recovery.

### Flashing the ROM

* Start by formatting your `/data` partition
    * **THIS WILL ERASE ALL YOUR DATA INCLUDING YOUR INTERNAL STORAGE**
    * Go to `Factory Reset -> Format data` in the Lineage Recovery using Volume keys
* Next, sideload the rom
    * Go to `Apply Update > From ADB` in the Lineage Recovery using Volume Keys
    * On your PC, type `adb sideload <path to rom.zip>` (without the `<>`) (You can safely Ignore any "Signature verification
failed" errors and select "Yes")
    * If the recovery asks for rebooting to install additional packages, select `NO`
    * If everything went fine, reboot to your new LineageOS installation using `Reboot System` in LineageOS Recovery

* If you want to install Google Apps, you may need to wait for LineageOS to boot completely, then reboot to recovery, format data and flash the Gapps zip using `adb sideload`
