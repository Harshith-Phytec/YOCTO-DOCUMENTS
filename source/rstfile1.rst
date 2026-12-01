.. START:section:0:0
Customizing Device Tree and Applying Changes
============================================

.. END:section:0:0

.. START:section:0:1
Purpose and scope
=================

.. END:section:0:1

.. START:main_content:0:1
Make a controlled device-tree change in a customer layer, build the correct DTB/overlay and ensure the bootloader loads the intended artifact.

.. END:main_content:0:1

.. START:section:0:2
Customer questions covered
==========================

.. END:section:0:2

.. START:list:0:2:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["Where are device-tree sources located?", "How do I patch a vendor device tree without modifying the BSP layer?", "How do I confirm the target booted with the updated DTB?"]}

- Where are device-tree sources located?
- How do I patch a vendor device tree without modifying the BSP layer?
- How do I confirm the target booted with the updated DTB?

.. END:list:0:2:0

.. START:section:0:3
Before you start
================

.. END:section:0:3

.. START:main_content:0:3
| Exact PHYTEC board, carrier revision, SoC and BSP release.
| The device-tree source and build flow used by the selected kernel recipe.
| Serial console or another reliable recovery method.

.. END:main_content:0:3

.. START:tip:0:3:0

.. tip::

   **Important:** Examples are release-dependent starting points. Replace placeholders and validate syntax, package names, paths and supported features against the selected PHYTEC BSP.

.. END:tip:0:3:0

.. START:section:0:4
Step-by-step procedure
======================

.. END:section:0:4

Locate the active device-tree source
------------------------------------

Inspect the kernel recipe, its SRC_URI, patches and KERNEL_DEVICETREE value. Do not assume all BSPs use the same source directory or naming scheme.

.. START:code:0:4:1

.. code-block:: console

   bitbake -e virtual/kernel | grep -E '^(S|WORKDIR|KERNEL_DEVICETREE)='
   bitbake-layers show-appends | grep -i linux

.. END:code:0:4:1

Add a patch in the customer layer
---------------------------------

Create a .bbappend matching the vendor kernel recipe name/version. Place patch files in a files/ directory and add them with SRC_URI. Use the exact recipe naming and append wildcard policy supported by the BSP.

.. START:code:0:4:3

.. code-block:: console

   # Example append (filename must match the active kernel recipe)
   FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
   SRC_URI:append = " file://0001-board-enable-feature.patch"

.. END:code:0:4:3

Make a minimal, hardware-checked change
---------------------------------------

Use the correct pinctrl, regulator, clock, interrupt, bus address and status properties. Confirm the binding and SoC/board electrical design. A syntactically valid DTS can still be electrically unsafe.

Build and inspect the DTB
-------------------------

Build the kernel recipe and confirm the expected DTB/DTBO is deployed. Use dtc/fdtget where available to inspect the compiled output.

.. START:code:0:4:6

.. code-block:: console

   bitbake virtual/kernel
   find <deploy-dir> -type f \( -name '*.dtb' -o -name '*.dtbo' \)
   dtc -I dtb -O dts -o /tmp/active.dts <deployed-board.dtb>

.. END:code:0:4:6

Ensure the bootloader selects the new artifact
----------------------------------------------

Follow the BSP's boot flow: extlinux, U-Boot environment, FIT image, boot script or vendor-specific mechanism. Back up the working boot configuration and keep a recovery image.

Verify on the running target
----------------------------

Inspect the live device tree and driver probe messages. Confirm the updated property is present in /proc/device-tree or by decompiling the live tree where supported.

.. START:code:0:4:9

.. code-block:: console

   tr -d '\0' </proc/device-tree/model
   find /proc/device-tree -maxdepth 3 -type f | head
   dmesg | grep -Ei 'probe|error|defer|pinctrl'

.. END:code:0:4:9

.. START:section:0:5
Expected result / verification
==============================

.. END:section:0:5

.. START:main_content:0:5
| The kernel recipe applies the intended patch without fuzz or rejects.
| The deployed DTB is the expected machine-specific file and contains the modified node/property.
| The bootloader loads that DTB and the intended driver binds successfully.

.. END:main_content:0:5

.. START:section:0:6
Common symptoms and corrective actions
======================================

.. END:section:0:6

.. START:table:0:6:1

.. csv-table::
   :header: "Symptom", "What to check / corrective action"

   "Patch not applied", "Check append filename, FILESEXTRAPATHS, patch path and bitbake -e virtual/kernel SRC_URI."
   "DTB rebuilt but no runtime change", "Check bootloader selection, FIT/extlinux configuration, boot partition and deployed filename."
   "Driver probe deferred or fails", "Inspect regulator, clock, reset GPIO, pinctrl, interrupt and dependency-provider logs."
   "Board no longer boots", "Restore the known-good DTB/boot image using the documented recovery procedure; review electrical and boot-critical nodes."

.. END:table:0:6:1

.. START:section:0:7
BSP and product cautions
========================

.. END:section:0:7

.. START:main_content:0:7
Device-tree edits can affect power rails, pin multiplexing, storage and boot-critical interfaces. Validate against the board schematic and PHYTEC release notes; keep a tested rollback path.

.. END:main_content:0:7

.. START:section:0:8
When to contact PHYTEC support
==============================

.. END:section:0:8

.. START:main_content:0:8
Provide the exact board/SOM and carrier-board revision; BSP release/tag and repository revisions; host/container OS; MACHINE and DISTRO values; complete command and relevant task log or serial-console output; steps already attempted; and whether the issue reproduces on an unmodified PHYTEC reference image.

.. END:main_content:0:8
