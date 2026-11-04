Device Tree, Pin Multiplexing and Peripheral Troubleshooting
============================================================

Scope
-----

Use this guide to check whether a peripheral is supported, enabled and correctly
routed on a PHYTEC SOM/carrier-board combination. Device-tree sources,
overlays, pin assignments and connector mappings are board- and release-specific;
always use the matching Hardware Manual, schematic and BSP interface guide.

Customer questions covered
--------------------------

- How do I identify the device tree that is used by my PHYTEC board?
- How do I check whether a peripheral is supported and enabled in the current BSP?
- Why is an I2C, SPI, UART, GPIO or CAN device not detected?
- How do I verify pin multiplexing and avoid conflicts on a custom carrier board?
- How do I make a permanent device-tree change in Yocto?

Before you start
----------------

- Record the exact SOM part number and revision, carrier-board model/revision,
  BSP release/tag, machine and kernel version.
- Use the matching PHYTEC Hardware Manual, carrier-board schematic, connector
  pinout and BSP interface guide. A SoC may support an interface that is not
  routed or populated on a particular carrier board.
- Keep a known-good bootable image and a copy of the original device tree.
  Confirm voltage levels, pull-ups, termination and external wiring before
  probing signals.
- Do not assume GPIO numbers, device names, connector positions or pinmux
  settings are identical across boards or releases.

1. Identify the active device tree and kernel source
----------------------------------------------------

.. code-block:: bash

   # On the running target: identify the board and compatibility string
   tr -d '\0' < /proc/device-tree/model; echo
   tr '\0' '\n' < /proc/device-tree/compatible

   # Check kernel version and boot arguments
   uname -r
   cat /proc/cmdline

   # In the initialized Yocto build environment: inspect kernel paths
   bitbake -e virtual/kernel | grep -E '^(MACHINE|WORKDIR|S|DEPLOY_DIR_IMAGE)='

Path guidance: The active kernel recipe and its DTS/DTSI files differ by PHYTEC
BSP. Use the ``S`` and ``WORKDIR`` values printed by BitBake and the
device-tree filenames in the release notes; do not copy paths from another
product family.

2. Check device-tree status and pin multiplexing
------------------------------------------------

#. Compare the intended interface with the PHYTEC release notes and interface
   guide. Check whether it is enabled by default, supplied through an overlay, or
   reserved for another function.
#. On the target, inspect the loaded device tree under ``/proc/device-tree``.
   Where the kernel exports the flattened tree, ``/sys/firmware/fdt`` may also
   be present. The existence and path of these files depend on the kernel
   configuration.
#. If debugfs is available, inspect pinctrl state. Mount debugfs only if it is
   not already mounted and you have the required permissions.
#. Check for pin conflicts: one SoC pad cannot normally serve two peripheral
   functions at the same time. Confirm the carrier-board routing and any required
   external mux, jumper or expansion-board setting.

.. code-block:: bash

   # Optional: inspect pinctrl debug information on target
   mount -t debugfs none /sys/kernel/debug 2>/dev/null || true
   find /sys/kernel/debug/pinctrl -maxdepth 2 -type f -print 2>/dev/null

   # Common kernel diagnostic messages
   dmesg | grep -iE 'pinctrl|gpio|i2c|spi|uart|can|probe|error|fail'

3. Check the peripheral from Linux userspace
--------------------------------------------

.. list-table:: Peripheral checks
   :widths: 15 35 50
   :header-rows: 1

   * - Interface
     - Initial checks
     - Important cautions
   * - GPIO
     - ``gpiodetect; gpioinfo; cat /sys/kernel/debug/gpio``
     - Use ``libgpiod`` tools where available. Chip numbers can change; a line
       already claimed by a kernel driver cannot be used as a free GPIO.
   * - I2C
     - ``i2cdetect -l; ls -l /dev/i2c-*; dmesg | grep -i i2c``
     - Do not scan an active I2C bus by default. Some devices react badly to
       probe transactions. Follow the board guide and device datasheet.
   * - SPI
     - ``ls -l /dev/spidev*; ls /sys/bus/spi/devices/``
     - A ``spidev`` node appears only when the controller, pinmux, device-tree
       child and userspace driver configuration are correct.
   * - UART
     - ``ls -l /dev/tty*; dmesg | grep -i tty``
     - Check the documented connector, UART instance, pinmux and console/getty
       use. Do not connect RS-232 voltage levels directly to logic-level UART
       pins.
   * - CAN
     - ``ip -details link show; dmesg | grep -i can``
     - Confirm the controller/transceiver, termination, bitrate and physical bus
       wiring. Interface name may not be ``can0``.

4. Make a permanent device-tree change
--------------------------------------

#. Start from the device tree and overlay provided for the exact PHYTEC board
   and BSP release. Make the smallest change needed and retain the SOM include
   files supplied by PHYTEC.
#. Store the change in a customer-owned meta-layer using the kernel recipe
   extension or the BSP-supported device-tree overlay mechanism. Avoid making
   the only copy under ``tmp/work``; BitBake can recreate that directory.
#. Rebuild the relevant kernel/device-tree target and then the complete image or
   deployable artifact required by the BSP. Follow the release-specific
   flashing/update procedure.
#. After reboot, confirm the intended DTB/overlay is selected and inspect
   ``dmesg``, device nodes and peripheral behavior.

.. code-block:: bash

   # Example discovery commands; replace <kernel-recipe> with the BSP recipe name
   bitbake-layers show-appends
   bitbake -e <kernel-recipe> | grep -E '^(WORKDIR|S|DEPLOY_DIR_IMAGE)='

   # Check the kernel task logs if the device tree fails to build
   # Look in the recipe's temp directory for log.do_compile / log.do_deploy

Common symptoms and corrective actions
--------------------------------------

.. list-table:: Common symptoms and actions
   :widths: 30 70
   :header-rows: 1

   * - Symptom
     - What to check / action
   * - Peripheral node is absent
     - Confirm the selected DTB/overlay, node status, compatible string,
       address, clocks, resets, regulators and required pinctrl entries.
   * - I2C device is not detected
     - Check bus is enabled, correct address, pull-ups, power, connector routing
       and device driver. Avoid indiscriminate bus scans.
   * - GPIO reports busy
     - The line may be claimed by an LED, button, regulator or another driver.
       Check ``gpioinfo`` and ``/sys/kernel/debug/gpio``; use a different
       documented free line.
   * - SPI/UART device node missing
     - Verify controller enablement, pinmux, child node, driver configuration and
       whether another function owns the pins.
   * - Build fails after DTS change
     - Inspect kernel recipe ``log.do_compile`` and patch logs; check DTS
       syntax, include paths, labels/phandles and whether the correct recipe
       received the change.

Verification and support escalation
-----------------------------------

- Verify the actual loaded device tree, kernel version, expected device node,
  driver binding and successful peripheral communication using the PHYTEC
  interface guide.
- If unresolved, provide SOM/carrier revisions, BSP tag, machine, kernel
  version, exact connector/pin and peripheral part number, device-tree diff,
  complete ``dmesg``, pinctrl/gpio output and test setup. Redact secrets.

Official references
-------------------

- PHYTEC phyCORE-AM62x interface guides
- PHYTEC phyCORE-AM62x GPIO guide
- PHYTEC phyCORE-AM62x UART guide
- PHYTEC phyCORE-AM62x release notes / device-tree summary
- Linux kernel device-tree usage model
