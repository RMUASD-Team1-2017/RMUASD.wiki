We use the VF61 module mounted on a IRIS carrier board.

We have installed angstrøm Linux as the OS. This was done by booting the board in recovery mode, by shortening JP1 pin 1 and 2.
This allowed us to load U-boot into ram, and then afterwards to flash U-boot from a usb stick.
After flashing U-boot, we could flash Angstrøm from the USB.

After Angstrøm was installed, we setup network and dns using systemd-networkd and systemd-resolvd (remember to uninstall connman).

We installed dropbear for ssh access.

Pin lists can be seen [here](http://docs.toradex.com/100069-iris-datasheet.pdf)

The login for the board is root:drone