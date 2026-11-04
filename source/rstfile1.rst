.. START:section:0:1
Overview
========

.. END:section:0:1

.. START:main_content:0:1
| The kit ships with a pre-flashed SD card (phytec-qt6demo-image) that boots directly. The eMMC holds only U-Boot by
| default. This guide writes a BSP image to an SD card, boots from it, and then installs the image to the eMMC.

.. END:main_content:0:1

.. START:section:0:0
Getting Started with the phyFLEX-i.MX 8M Plus
=============================================

.. END:section:0:0

.. START:table:0:0:0

.. csv-table::
   :header: "Item", "Value"

   "Reference", "PHYTEC BSP manual BSP-Yocto-NXP-i.MX8MP-PD26.1.y, chapters 2 and 4"
   "BSP release", "BSP-Yocto-NXP-i.MX8MP-PD26.1.0, machine imx8mp-phyflex-libra-rdk-2"
   "Image", "phytec-qt6demo-image (distro ampliphy-vendor)"

.. END:table:0:0:0

.. START:section:0:2
Step 1: Get the Image
=====================

.. END:section:0:2

.. START:code:0:2:0

.. code-block:: console

   SERVER=https://download.phytec.de/Software/Linux/BSP-Yocto-i.MX8MP
   BASE=$SERVER/BSP-Yocto-NXP-i.MX8MP-PD26.1.0/images/ampliphy-vendor
   IMG=phytec-qt6demo-image-imx8mp-phyflex-libra-rdk-2
   wget $BASE/imx8mp-phyflex-libra-rdk-2/$IMG.rootfs.partup
   wget $BASE/imx8mp-phyflex-libra-rdk-2/$IMG.rootfs.wic.xz

.. END:code:0:2:0

.. START:list:0:2:1

.. LIST_META: {"type": "lineblock", "head": "", "items": ["The .partup package is recommended: it writes faster than dd, uses the full device capacity and handles eMMC specifics.", "The .wic.xz image is for dd or bmaptool (which also needs the .wic.bmap file next to it)."]}

| The .partup package is recommended: it writes faster than dd, uses the full device capacity and handles eMMC specifics.
| The .wic.xz image is for dd or bmaptool (which also needs the .wic.bmap file next to it).

.. END:list:0:2:1

.. START:section:0:3
Step 4: Boot from the SD Card
=============================

.. END:section:0:3

.. START:list:0:3:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["Set the bootmode switch S1 to the SD card position (figure in Section 4.1 of the manual).", "Insert the SD card and connect the host to the debug USB-C connector X14, which provides the serial console.", "Power up the board."]}

- Set the bootmode switch S1 to the SD card position (figure in Section 4.1 of the manual).
- Insert the SD card and connect the host to the debug USB-C connector X14, which provides the serial console.
- Power up the board.

.. END:list:0:3:0

A good boot ends at a login prompt. findmnt / should show a root on /dev/mmcblk1pN (SD card).

.. START:section:0:4
Step 5: Boot from the eMMC
==========================

.. END:section:0:4

.. START:main_content:0:4
| Install the image to the eMMC from Linux running on the board. Boot from the SD card (Step 4) and copy the .partup file to
| the board, for example to the SD card's root partition or over the network with scp. Then write the whole eMMC device, MMC
| device 2 without a partition number:

.. END:main_content:0:4

.. START:section:0:5
Step 2: Find the SD Card Device
===============================

.. END:section:0:5

.. START:warning:0:5:0

.. warning::

   | Warning: All data on the selected device is erased without a further question. A wrong device name can destroy your
   | host system.

.. END:warning:0:5:0

.. START:list:0:5:1

.. LIST_META: {"type": "bullet", "head": "", "items": ["Remove the SD card and run lsblk; insert it and run lsblk again.", "The new entries are the SD card. Confirm the name with sudo dmesg (for example /dev/sde).", "Unmount all its partitions: sudo umount /dev/sde1, sudo umount /dev/sde2."]}

- Remove the SD card and run lsblk; insert it and run lsblk again.
- The new entries are the SD card. Confirm the name with sudo dmesg (for example /dev/sde).
- Unmount all its partitions: sudo umount /dev/sde1, sudo umount /dev/sde2.

.. END:list:0:5:1

Below, replace /dev/sdX with your device (the whole device, not a partition).

.. START:section:0:6
Step 3: Write the SD Card
=========================

.. END:section:0:6

.. START:code:0:6:0

.. code-block:: console

   # partup (recommended)
   sudo partup install $IMG.rootfs.partup /dev/sdX
   # or bmaptool
   sudo apt install bmap-tools
   bmaptool copy $IMG.rootfs.wic.xz /dev/sdX
   # or dd
   xzcat $IMG.rootfs.wic.xz | sudo dd of=/dev/sdX bs=1M conv=fsync status=progress

.. END:code:0:6:0

.. START:list:0:6:1

.. LIST_META: {"type": "bullet", "head": "", "items": ["partup also erases an old U-Boot environment; bmaptool does not, so one can survive the write.", "Hosts with resize2fs 1.46.6 or older (such as Ubuntu 22.04) cannot write partup packages to an SD card. Use a newer host or bmaptool or dd."]}

- partup also erases an old U-Boot environment; bmaptool does not, so one can survive the write.
- Hosts with resize2fs 1.46.6 or older (such as Ubuntu 22.04) cannot write partup packages to an SD card. Use a newer host or bmaptool or dd.

.. END:list:0:6:1

Run sync and remove the card when the write has finished.

.. START:section:0:7
Step 4: Boot from the SD Card
=============================

.. END:section:0:7

.. START:list:0:7:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["Set the bootmode switch S1 to the SD card position (figure in Section 4.1 of the manual).", "Insert the SD card and connect the host to the debug USB-C connector X14, which provides the serial console.", "Power up the board."]}

- Set the bootmode switch S1 to the SD card position (figure in Section 4.1 of the manual).
- Insert the SD card and connect the host to the debug USB-C connector X14, which provides the serial console.
- Power up the board.

.. END:list:0:7:0

A good boot ends at a login prompt. findmnt / should show a root on /dev/mmcblk1pN (SD card).

.. START:section:0:8
Step 5: Boot from the eMMC
==========================

.. END:section:0:8

.. START:main_content:0:8
| Install the image to the eMMC from Linux running on the board. Boot from the SD card (Step 4) and copy the .partup file to
| the board, for example to the SD card's root partition or over the network with scp. Then write the whole eMMC device, MMC
| device 2 without a partition number:

.. END:main_content:0:8

.. START:code:0:8:0

.. code-block:: console

   target:~$ IMG=phytec-qt6demo-image-imx8mp-phyflex-libra-rdk-2
   target:~$ ls /dev/mmcblk2
   # eMMC (the SD card is mmcblk1)
   target:~$ partup install $IMG.rootfs.partup /dev/mmcblk2

.. END:code:0:8:0

.. START:list:0:8:1

.. LIST_META: {"type": "bullet", "head": "", "items": ["| The partup package uses the full eMMC capacity. As an alternative, bmaptool copy $IMG.rootfs.wic.xz /dev/mmcblk2 works,", "| but the root partition then does not use the full space.", "When the write is complete:"]}

- | The partup package uses the full eMMC capacity. As an alternative, bmaptool copy $IMG.rootfs.wic.xz /dev/mmcblk2 works,
- | but the root partition then does not use the full space.
- When the write is complete:

.. END:list:0:8:1

.. START:list:0:8:2

.. LIST_META: {"type": "bullet", "head": "", "items": ["Power off the board and remove the SD card.", "Set the bootmode switch S1 to the e.MMC position (Section 4.1 of the manual).", "Power on. findmnt / should now show a root on /dev/mmcblk2pN."]}

- Power off the board and remove the SD card.
- Set the bootmode switch S1 to the e.MMC position (Section 4.1 of the manual).
- Power on. findmnt / should now show a root on /dev/mmcblk2pN.

.. END:list:0:8:2

.. START:note:0:8:3

.. note::

   | Note: Other ways to flash the eMMC are in Section 4.2 of the manual: network, USB stick, U-Boot (images under 1 GB)
   | and UUU

.. END:note:0:8:3

.. START:section:0:9
Troubleshooting
===============

.. END:section:0:9

.. START:table:0:9:0

.. csv-table::
   :header: "Symptom", "Action"

   "No boot or console output", "Check switch S1 for the chosen boot source, the USB-C cable at X14 and the power supply."
   "Write fails or device busy", "Unmount all partitions of the card (Step 2)."
   "Still boots from SD card", "Remove the SD card and set S1 to e.MMC."
   "Old U-Boot settings remain", "Typical after bmaptool. Use partup, or reset the environment in U-Boot."

.. END:table:0:9:0
