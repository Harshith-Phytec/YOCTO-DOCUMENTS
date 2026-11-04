.. START:section:0:0
Purpose and scope
=================

.. END:section:0:0

.. START:main_content:0:0
| Show how to build the documented default image target and locate the resulting bootable image and individual BSP
| components.

.. END:main_content:0:0

.. START:table:0:0:0

.. csv-table:: Document Applicability
   :header: "Item", "Value"
   :widths: 25, 75
   :align: center

   "Applies to", "PHYTEC Linux BSPs built with Yocto (Ampliphy distro)"
   "Example", "phyCORE-AM67x, release BSP-Yocto-Ampliphy-AM67x-PD25.1.1, machine phyboard-rigel-am67xx-1"
   "Environment", "Ubuntu host or the Docker build container from the companion Docker guide"

.. END:table:0:0:0

.. START:section:0:1
Overview
========

.. END:section:0:1

.. START:main_content:0:1
| Each PHYTEC BSP release has one default image that PHYTEC builds and validates. It is the best first build for a
| development kit. This guide shows how to build it and where to find the results. The default image and deploy folder differ by
| release, so confirm them in your BSP manual:

.. END:main_content:0:1

.. START:table:0:1:0

.. csv-table:: Table 1. Default image and deploy directory by BSP release
   :header: "BSP release (examples)", "Default image", "Deploy directory"
   :widths: 30, 30, 40
   :align: center

   "AM67x PD25.1.1, i.MX8X PD24.1.y", "phytec-headless-image", "$BUILDDIR/deploy-ampliphy-vendor/images/<machine>/"
   "AM57x PD23.1.1 / PD24.1.0", "phytec-qt5demo-image", "$BUILDDIR/deploy/images/<machine>/"
   "i.MX8X PD21.1.0 (older)", "imx-image-multimedia", "$BUILDDIR/tmp/deploy/images/<machine>/"

.. END:table:0:1:0

| **Requirements:** a 64-bit Linux host (or the Docker container), at least 50 GB free disk (100 GB recommended), 8 GB RAM or
| more, internet access, and Git configured with your name and email.

.. START:warning:0:1:2

.. warning::

   Build as a normal, non-root user. Some Yocto releases refuse to run BitBake as root.

.. END:warning:0:1:2

.. START:section:0:2
Fetching the BSP Sources
========================

.. END:section:0:2

.. START:main_content:0:2
Create a directory for the release and fetch all meta-layers with PHYTEC's phyLinux script:

.. END:main_content:0:2

.. START:code:0:2:0

.. code-block:: console

   $ mkdir -p ~/BSP-Yocto-Ampliphy-AM67x-PD25.1.1/yocto
   $ cd ~/BSP-Yocto-Ampliphy-AM67x-PD25.1.1/yocto
   $ # install phyLinux once, if not present
   $ wget https://download.phytec.de/Software/Linux/Yocto/Tools/phyLinux
   $ chmod +x phyLinux && sudo mv phyLinux /usr/local/bin/
   $ phyLinux init -p am67x -r BSP-Yocto-Ampliphy-AM67x-PD25.1.1

.. END:code:0:2:0

| Use the SoC identifier and release name of your kit; running phyLinux init without arguments starts an interactive selection.
| When asked for the build target, choose the default image (for example phytec-headless-image).

.. START:note:0:2:2

.. note::

   | Use the SoC identifier and release name of your kit; running phyLinux init without arguments starts an interactive selection.
   | When asked for the build target, choose the default image (for example phytec-headless-image).

.. END:note:0:2:2

.. START:section:0:3
Building the Default Image
==========================

.. END:section:0:3

.. START:code:0:3:0

.. code-block:: console

   $ source sources/poky/oe-init-build-env
   # repeat in every new shell
   $ grep -E "^(MACHINE|DISTRO)" conf/local.conf # confirm the target machine
   $ bitbake phytec-headless-image

.. END:code:0:3:0

The environment script creates and enters the build/ directory and sets $BUILDDIR. Use the image name of your own release in the bitbake command. To target another module variant, change MACHINE in conf/local.conf.

.. START:list:0:3:2

.. LIST_META: {"type": "bullet", "head": "", "items": ["The first build takes one to several hours, depending on CPU, RAM, disk and network.", "If it is interrupted, run the same command again; completed tasks are cached.", "Success means the build ends without ERROR lines."]}

- The first build takes one to several hours, depending on CPU, RAM, disk and network.
- If it is interrupted, run the same command again; completed tasks are cached.
- Success means the build ends without ERROR lines.

.. END:list:0:3:2

.. START:section:0:4
Finding the Generated Artifacts
===============================

.. END:section:0:4

Locate the deploy directory
---------------------------

The images are in the deploy directory, for the example $BUILDDIR/deploy-ampliphy-vendor/images/phyboard-rigel- am67xx-1/. Because the path varies by release, ask BitBake for the exact location:

.. START:code:0:4:1

.. code-block:: console

   $ bitbake -e phytec-headless-image | grep -E "^(DEPLOY_DIR_IMAGE|TMPDIR|DL_DIR|SSTATE_DIR)="

.. END:code:0:4:1

Main files
----------

| Image names follow the pattern <image>-<machine>.rootfs.<format>. Builds also keep a timestamped copy; the name without
| a timestamp is a link to the newest one. The exact set depends on the SoC and release:

.. START:table:0:4:3

.. csv-table:: Table 2. Main generated image and BSP files
   :header: "File", "Description", "Use"
   :widths: 25, 45, 30
   :align: center

   "*.rootfs.wic.xz", "Complete compressed disk image (bootloader, kernel, rootfs)", "SD card / eMMC"
   "*.rootfs.partup", "PHYTEC partup package", "Install with partup"
   "*.rootfs.tar.xz", "Root filesystem archive", "NFS root"
   "Image, *.dtb, *.dtbo", "Kernel, device trees and overlays", "Network boot"
   "u-boot.img, SPL, flash.bin", "Bootloader (names depend on SoC)", "Boot media"
   "*.rootfs.manifest", "Packages installed in the image", "Audit"

.. END:table:0:4:3

.. START:tip:0:4:4

.. tip::

   The .wic.xz file alone is enough to create a bootable SD card.

.. END:tip:0:4:4

Other build output
------------------

.. START:table:0:4:6

.. csv-table:: Table 3. Other build output directories
   :header: "Path (under $BUILDDIR)", "Contents"
   :widths: 35, 65
   :align: center

   "deploy*/sdk/", "SDK installer, created with bitbake <image> -c populate_sdk"
   "tmp/work/<arch>/<recipe>/<ver>/temp/", "Task logs, for example log.do_compile; BitBake prints the path when a task fails"
   "downloads/, sstate-cache/", "Downloaded sources and the shared-state cache that speeds up rebuilds"
   "conf/", "local.conf and bblayers.conf"

.. END:table:0:4:6

.. START:section:0:5
Verifying and Using the Image
=============================

.. END:section:0:5

.. START:code:0:5:0

.. code-block:: console

   $ cd $BUILDDIR/deploy-ampliphy-vendor/images/phyboard-rigel-am67xx-1/
   $ xz -t *.wic.xz && echo OK
   # integrity check
   $ sha256sum *.wic.xz > SHA256SUMS
   $ lsblk -o NAME,SIZE,MODEL
   # record checksums
   # identify the SD card first
   $ xzcat <image>.rootfs.wic.xz | sudo dd of=/dev/sdX bs=4M conv=fsync status=progress
   sync

.. END:code:0:5:0

.. START:warning:0:5:1

.. warning::

   dd overwrites the target device without asking. Check the device name with lsblk twice and unmount its partitions first. For .partup images and eMMC, follow your BSP manual.

.. END:warning:0:5:1

.. START:section:0:6
Rebuilding and Troubleshooting
==============================

.. END:section:0:6

.. START:main_content:0:6
Run bitbake <image> again for an incremental rebuild. To force a single recipe to rebuild, use bitbake <recipe> -c cleansstate; add -c cleanall to also remove its downloads. Keep downloads/ and sstate-cache/ unless you need space.

.. END:main_content:0:6

.. START:table:0:6:0

.. csv-table:: Table 4. Common build and image troubleshooting
   :header: "Symptom", "Solution"
   :widths: 35, 65
   :align: center

   "bitbake: command not found", "Run source sources/poky/oe-init-build-env in this shell."
   "phyLinux: command not found", "Move it to /usr/local/bin or run ./phyLinux."
   "BitBake refuses to run as root", "Build as a non-root user."
   "Fetch or checksum errors", "Check network, proxy and git:// access; retry, or run bitbake <recipe> -c cleanall."
   "No space left on device", "Free disk space or move DL_DIR and SSTATE_DIR to a larger disk."
   "Image file not found", "Wrong deploy path. Use the bitbake -e query in Section 6.1."
   "Image does not boot", "Check that MACHINE matches the board, the card was fully written, and the boot switches match the manual."

.. END:table:0:6:0
